# Libs
+ Microsoft.Extension.Host
+ Microsoft.Extension.Logging
+ Micorosft.Extension.Configuration
+ Micorosft.Extension.DependencyInjection
+ Microsoft.Extensions.FileProviders

# Class
+ Microsoft.Extensions.FileProviders.PhysicalFileProvider.Watch(string path): Creates an IChangeToken for the specified filter.
```csharp
 _changeTokenRegistration = Microsoft.Extensions.Primitives.ChangeToken.OnChange(
                    () => PhysicalFileProvider.Watch(Source.Path),
                    () =>
                    {
                        Thread.Sleep(Source.ReloadDelay);
                        Load(reload: true);
                    });
```