## Despliegue para Windows  

**1**. Cambiamos la versión de la aplicación a la 1.0.0 en el pubspec.yaml
  
**2**. Añadimos soporte para Windows a la aplicación usando el comando **flutter create --platforms=windows**.  
  
**3**. Compilamos la aplicación para generar un archivo exe usando en la terminal de flutter el comando **flutter build windows**.  
  
**4**. Creamos un instalador usando herramientas como Inno Setup o creamos un zip con la carpera Release.  

---

## Despliegue para Android  

**1**. Cambiamos la version de la aplicación a la 1.0.0 en el pubspec.yaml.  
  
**2**. Cambiamos el applicationId dentro de build.gradle por un nombre unico y nos aseguramos de que en Android Manifest el nombre sea el mismo.  
  
**3**. Creamos una firma usando el comando **keytool -genkey -v -keystore c:\Users\USUARIO\upload-keystore.jks -storetype JKS -keyalg RSA -keysize 2048 -validity 10000 -alias bar**.  
  
**4**. Crear el archivo key.properties y añadimos la contraseña, el nombre del proyecto y la ruta de la keystore.  
  
**5**. Añadimos a build.gradle la configuración para usar el archivo key.properties.  
  
**6**. Ejecutar en la terminal el comando **flutter build appbundle**  para genera el archivo aab.  
  
**7**. Crear una cuenta de desarrollador en Google Play y subir el archivo aab en la sección de producción. 

---

## Despliegue para iOS  

Requisitos:  

- Mac.  
- Cuenta de Apple Developer($99)/año.  
- Instalar CocoaPods con el comando **sudo gem install cocoapods**.  
- Instalar Xcode desde la App Store.  

Pasos para el despliegue:  

**1**. Ir a la carpeta Runner.xcworkspace en Xcode.
    
**2**. En la pestaña General -> Signing selecciamos el equipo.
    
**3**. Nos aseguramos que el Bundle Identifier sea único.  
  
**4**. Configuramos en numero de versión en "Identity".  
  
**5**. Ejecuta el comando **flutter build ios --release** en la raiz del proyecto.  
  
**6**. En Xcode seleccionamos Product > Archive.  
  
**7**. Selecciona la build y se hace click en Distibute App.  
  
**8**. Pulsar App Store Connect e iniciar sesión.  
  
**9**. Crear un registro para la aplicación.   
  
**10**. Rellenar los metadatos.  
  
**11**. Seleccionar la build subida desde Xcode y enviarla a revisión.  

---

## Despliegue en Web  

**1**. Configurar el proyecto para poder desplegarlo usando el comando **flutter build web** lo que crea la carpeta web.  
  
**2**. Crear un repositorio en Git y subir la carpeta web.  
  
**3**. Crear una cuenta en Vercel y enlazar la cuenta de GitHub.  
  
**4**. Buscar el proyecto y configurar el despliegue.  




 
