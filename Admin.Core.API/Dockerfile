# ============================
#       BUILD STAGE
# ============================
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src

COPY Admin.Core.API/*.csproj ./Admin.Core.API/
COPY Admin.Core.Domain/*.csproj ./Admin.Core.Domain/
RUN dotnet restore ./Admin.Core.API/Admin.Core.API.csproj

COPY . .
RUN dotnet publish ./Admin.Core.API/Admin.Core.API.csproj \
    -c Release \
    -o /app/publish \
    --self-contained false \
    /p:UseAppHost=false \
    /p:PublishReadyToRun=true

# ============================
#       RUNTIME STAGE
# ============================
FROM mcr.microsoft.com/dotnet/aspnet:7.0-alpine AS final
WORKDIR /app

# ✅ KEEP tzdata
RUN apk add --no-cache tzdata

ENV TZ=Asia/Kolkata

COPY --from=build /app/publish .
EXPOSE 80
ENTRYPOINT ["dotnet", "Admin.Core.API.dll"]

