# Receta — Secretos con Azure Key Vault y user-secrets

| Ambiente | De dónde salen los secretos |
|---|---|
| Local | `dotnet user-secrets` |
| Desplegado | Azure Key Vault, si `KeyVaultConfig:Url` tiene valor |

**Reglas**: ningún secreto en `appsettings*.json`, en el código, en `API.http` ni en la conversación con la IA. `ClientSecret` también es un secreto: va como variable de entorno del despliegue, o no se usa.

## 1. Paquetes

| Paquete | Versión verificada | Licencia | Proyecto |
|---|---|---|---|
| `Azure.Extensions.AspNetCore.Configuration.Secrets` | 1.5.1 | MIT | API |
| `Azure.Identity` | 1.21.0 | MIT | API |
| `Azure.Security.KeyVault.Secrets` | 4.11.0 | MIT | API |

## 2. Código

`API/Configuration/KeyVaultConfigOptions.cs`:

```csharp
namespace API.Configuration;

/// <summary>
/// Azure Key Vault settings. Section <c>KeyVaultConfig</c>.
/// If <see cref="Url"/> is empty, Key Vault is not loaded (local development with user-secrets).
/// </summary>
public sealed class KeyVaultConfigOptions
{
    public const string SectionName = "KeyVaultConfig";

    public string Url { get; set; } = string.Empty;

    public int Delay { get; set; } = 2;

    public int MaxDelay { get; set; } = 16;

    public int MaxRetries { get; set; } = 5;

    public string ClientId { get; set; } = string.Empty;

    public string ClientSecret { get; set; } = string.Empty;

    public string DirectoryId { get; set; } = string.Empty;
}
```

`API/Extensions/VaultExtension.cs`:

```csharp
using API.Configuration;
using Azure.Core;
using Azure.Extensions.AspNetCore.Configuration.Secrets;
using Azure.Identity;
using Azure.Security.KeyVault.Secrets;

namespace API.Extensions;

public static class VaultExtension
{
    /// <summary>
    /// Adds Azure Key Vault as a configuration source when <c>KeyVaultConfig:Url</c> is defined.
    /// Without a URL (local development) the API uses appsettings, user-secrets and environment variables.
    /// </summary>
    public static WebApplicationBuilder AddKeyVaultIfConfigured( this WebApplicationBuilder builder )
    {
        KeyVaultConfigOptions options = new();
        builder.Configuration.GetSection( KeyVaultConfigOptions.SectionName ).Bind( options );

        if (string.IsNullOrWhiteSpace( options.Url ))
            return builder;

        SecretClientOptions clientOptions = new()
        {
            Retry =
            {
                Delay = TimeSpan.FromSeconds( options.Delay ),
                MaxDelay = TimeSpan.FromSeconds( options.MaxDelay ),
                MaxRetries = options.MaxRetries,
                Mode = RetryMode.Exponential,
            },
        };

        // With ClientSecret the current scheme of the environments is kept; without it
        // DefaultAzureCredential is used (az login locally, Managed/Workload Identity in Azure).
        TokenCredential credential = string.IsNullOrWhiteSpace( options.ClientSecret )
            ? new DefaultAzureCredential()
            : new ClientSecretCredential( options.DirectoryId, options.ClientId, options.ClientSecret );

        SecretClient client = new( new Uri( options.Url ), credential, clientOptions );

        builder.Configuration.AddAzureKeyVault( client, new AzureKeyVaultConfigurationOptions() );

        return builder;
    }
}
```

En `API/Program.cs`, **antes** de registrar las capas (leen la configuración al registrarse):

```csharp
builder.AddKeyVaultIfConfigured();
```

## 3. Configuración

```json
"KeyVaultConfig": {
  "Url": "",
  "ClientId": "",
  "ClientSecret": "",
  "DirectoryId": "",
  "Delay": 2,
  "MaxDelay": 16,
  "MaxRetries": 5
}
```

Los cuatro primeros valores quedan **vacíos** en el repo. Sin `ClientSecret` se usa la identidad administrada de Azure (o `az login` en local), que es la opción recomendada: no hay secreto que cuidar.

## 4. Agregar un secreto nuevo

1. El código lo lee como configuración normal: `configuration["Seccion:Llave"]` o con options.
2. En `appsettings.json` la llave va vacía, para que se vea que existe.
3. En Key Vault, `:` se escribe `--`: `Seccion:Llave` es el secreto `Seccion--Llave`.
4. En local: `dotnet user-secrets set "Seccion:Llave" "<valor>" --project API`.
5. Si el servicio no puede funcionar sin él, el arranque falla con un mensaje que dice **qué llave** falta, nunca su valor.

## 5. Checklist

- [ ] `git diff` no contiene ningún valor de secreto.
- [ ] El README del repo lista las llaves nuevas, sin valores.
- [ ] La identidad del servicio tiene permiso de lectura de secretos.
