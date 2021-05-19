# Microsoft docs
https://docs.microsoft.com/en-us/dotnet/core/extensions/configuration

# Provider configuration sources
+ Setting files, such as appsetting.json
+ Environment variables
+ Command-line arguments
+ Custom provides, installed or create
+ Directory files
+ In-memory .NET objects
+ Azure Key Vault
+ Azure App Configuration

# Major interface and interrelation
+ IConfigurationBuilder : Represents a type used to build application configuration.
+ IConfigurationSource : Represents a source of configuration key/values for an application.
+ IConfigurationProvider : Provides configuration key/values for an application.
+ IConfiguration : Represent a set of key/value application configuration properties.
+ IConfigurationRoot : Represent the root of an IConfiguration hierarchy.
+ IConfigurationSetion : Represent the root of application configuration values.