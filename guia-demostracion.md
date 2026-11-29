# Guía de Demostración — Broker MQTT con TLS y ACL en Azure

## 1. Antes de la demostración (Encender la VM)
Si apagaste la máquina virtual para ahorrar créditos:
1. Entra al [Portal de Azure](https://portal.azure.com) → **Virtual machines** → **`vm-mqtt`**.
2. Haz clic en **Iniciar (Start)** y espera ~1 minuto a que el estado cambie a *Running*.
3. *(Opcional)* Verifica por SSH que el contenedor esté corriendo:
   ```cmd
   ssh -i "C:\Users\edwar\Downloads\Mqqt\vm-mqtt_key.pem" azureuser@20.226.12.12
   cd ~/mqtt-project && docker compose ps
   ```
   *(Debe aparecer `emqx_tls` con estado `Up`).*

---

## 2. Demostración en CMD / PowerShell (Desde tu PC)

### Paso A: Verificar que el dominio resuelve a tu servidor en Azure
```cmd
nslookup mqtt-edwar.mooo.com.chickenkiller.com
```
*Debe mostrar la IP pública `20.226.12.12`.*

---

### Paso B: Probar publicación y suscripción con TLS y ACL (2 ventanas)

#### Ventana 1 — Backend (`backend_univ` escucha todos los sensores)
Ejecuta este comando (se quedará esperando mensajes):
```cmd
"C:\Program Files\mosquitto\mosquitto_sub.exe" -h mqtt-edwar.mooo.com.chickenkiller.com -p 8883 --cafile "C:\Program Files\Git\mingw64\etc\ssl\certs\ca-bundle.crt" -u backend_univ -P Backend123! -t "univ/edificio1/+/+/+/out" -v
```

#### Ventana 2 — Sensor (`sensor_temp_lab1` publica temperatura)
Ejecuta este comando para enviar un dato cifrado con TLS:
```cmd
"C:\Program Files\mosquitto\mosquitto_pub.exe" -h mqtt-edwar.mooo.com.chickenkiller.com -p 8883 --cafile "C:\Program Files\Git\mingw64\etc\ssl\certs\ca-bundle.crt" -u sensor_temp_lab1 -P Sensor123! -t "univ/edificio1/piso2/lab1/sensor_temp_lab1/out" -m "{\"temperatura\": 22.1, \"unidad\": \"celsius\"}"
```
*En la **Ventana 1** aparecerá al instante:*
`univ/edificio1/piso2/lab1/sensor_temp_lab1/out {"temperatura": 22.1, "unidad": "celsius"}`

---

### Paso C: Demostrar que la ACL bloquea accesos no autorizados
En la **Ventana 2**, intenta publicar desde `sensor_temp_lab1` en el canal de otro sensor (`sensor_temp_lab2`):
```cmd
"C:\Program Files\mosquitto\mosquitto_pub.exe" -h mqtt-edwar.mooo.com.chickenkiller.com -p 8883 --cafile "C:\Program Files\Git\mingw64\etc\ssl\certs\ca-bundle.crt" -u sensor_temp_lab1 -P Sensor123! -t "univ/edificio1/piso2/lab2/sensor_temp_lab2/out" -m "intento_no_autorizado"
```
*El mensaje **no** llegará a la Ventana 1 porque la ACL bloquea que un sensor escriba en el topic de otro.*

---

### Paso D (Opcional): Verificar certificado TLS y renovación automática (por SSH)
En tu sesión SSH dentro de la VM:
```bash
echo | openssl s_client -connect mqtt-edwar.mooo.com.chickenkiller.com:8883 -servername mqtt-edwar.mooo.com.chickenkiller.com 2>/dev/null | openssl x509 -noout -subject -dates
crontab -l
```

---

## 3. Cómo apagar la VM al terminar (Para no gastar créditos)
1. Ve al [Portal de Azure](https://portal.azure.com) → **Virtual machines** → **`vm-mqtt`**.
2. En la barra superior, haz clic en **Detener (Stop)** y confirma que **Sí**.
3. Espera a que el estado cambie a **Detenido (asignación cancelada) / Stopped (deallocated)**.

> **Nota:** Al usar **Detener** desde el Portal de Azure, la máquina deja de cobrar cómputo y tu IP pública (`20.226.12.12`), tus archivos y tus certificados se conservan intactos para cuando la vuelvas a encender.
