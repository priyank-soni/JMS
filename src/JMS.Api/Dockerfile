# Build from the solution root: docker build -f src/JMS.Api/Dockerfile .
# SDK pinned to match global.json so local and container builds run the same analyzers
FROM mcr.microsoft.com/dotnet/sdk:10.0.403 AS build
WORKDIR /src

# Restore first so NuGet packages stay cached until a project file changes
COPY ["Directory.Build.props", "Directory.Packages.props", "global.json", ".editorconfig", "BannedSymbols.txt", "./"]
COPY ["src/JMS.Domain/JMS.Domain.csproj", "src/JMS.Domain/"]
COPY ["src/JMS.Application/JMS.Application.csproj", "src/JMS.Application/"]
COPY ["src/JMS.Infrastructure/JMS.Infrastructure.csproj", "src/JMS.Infrastructure/"]
COPY ["src/JMS.Api/JMS.Api.csproj", "src/JMS.Api/"]
RUN dotnet restore "src/JMS.Api/JMS.Api.csproj"

COPY src/ src/
RUN dotnet publish "src/JMS.Api/JMS.Api.csproj" -c Release -o /app/publish --no-restore

FROM mcr.microsoft.com/dotnet/aspnet:10.0 AS runtime
WORKDIR /app
USER app
COPY --from=build /app/publish .
EXPOSE 8080
ENTRYPOINT ["dotnet", "JMS.Api.dll"]
