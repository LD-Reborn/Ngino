# Build stage
# Pinned for reproducibility; SDK layers are not part of the pushed image.
FROM mcr.microsoft.com/dotnet/sdk:10.0.405 AS build
WORKDIR /src

# Copy project files
COPY src/Ngino.Protocol/Ngino.Protocol.csproj src/Ngino.Protocol/
COPY src/Ngino.Server/Ngino.Server.csproj src/Ngino.Server/

# Restore dependencies
RUN dotnet restore src/Ngino.Server/Ngino.Server.csproj

# Copy remaining source code
COPY src/ src/

# Build the application
FROM build AS publish
WORKDIR /src/src/Ngino.Server
RUN dotnet publish Ngino.Server.csproj -c Release -o /app/publish --no-restore

# Runtime stage
# Pinned to 10.0.16: fixes CVE-2026-111497 (Brotli, fixed in 10.0.14),
# CVE-2026-128145 (JSON/CBOR DoS) and CVE-2026-136581 (Identity DoS, fixed in 10.0.16).
FROM mcr.microsoft.com/dotnet/aspnet:10.0.16 AS final
WORKDIR /app

# No native database packages needed:
# - Microsoft.Data.Sqlite ships its own bundled libe_sqlite3.so (SQLitePCLRaw.bundle_e_sqlite3)
# - ElmahCore.MySql uses MySql.Data, a fully managed ADO.NET connector
# The former libsqlite3-dev/libmysqlclient-dev installs only pulled in
# linux-libc-dev via libc6-dev (CVE-2026-53362/-53266/-52910/-98432).

# Create data directory for SQLite databases
RUN mkdir -p /app/App_Data

# Copy published files including wwwroot
COPY --from=publish /app/publish .

# Expose port
EXPOSE 8080

ENTRYPOINT ["dotnet", "Ngino.Server.dll"]
