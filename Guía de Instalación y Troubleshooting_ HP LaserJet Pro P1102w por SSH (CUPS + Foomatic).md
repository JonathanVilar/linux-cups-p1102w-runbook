# **Guía de Instalación y Troubleshooting: HP LaserJet Pro P1102w por SSH (CUPS \+ Foomatic)**

Procedimiento técnico para la instalación, diagnóstico y resolución de fallos de controladores propietarios en entornos Linux sin interfaz gráfica (headless/SSH), utilizando el driver libre foo2zjs como alternativa a HPLIP.

## **Entorno y Prerrequisitos**

* **Acceso:** Sesión SSH con privilegios de root.  
* **Dispositivo:** Impresora HP LaserJet Professional P1102w conectada vía USB.  
* **Sistema Operativo:** Distribuciones basadas en Debian/Ubuntu.

## **1\. Reconocimiento del Sistema y Paquetes Base**

Verificar la versión del sistema operativo y el kernel activo, y actualizar los repositorios:

```
cat /etc/os-release
uname -r
apt update
```

Instalar el servidor de impresión CUPS y utilidades básicas:

```
apt install -y cups cups-client cups-filters usbutils
```

**Nota:** Si la impresora no es reconocida por lsusb debido a la función *HP Smart Install* (que la presenta como una unidad de almacenamiento virtual), instalar usb-modeswitch:

```
apt install -y usb-modeswitch usb-modeswitch-data
```

*Tras instalarlo, apagar la impresora, desconectar el cable USB, volver a conectarlo y encender el equipo.*

## **2\. Intento con HPLIP y Diagnóstico del Fallo (Troubleshooting)**

Al intentar utilizar el flujo tradicional de HP (hplip \+ hp-plugin \-i), se presentaron dos bloqueos críticos en entornos *headless*:

1. **Error de PolicyKit (Unable to load pkit):**  
   El parámetro policy-kit en /etc/hp/hplip.conf figuraba sin resolver (policy-kit=@policytit@) y el módulo /usr/share/hplip/base/pkit.py estaba ausente.  
   * *Workaround aplicado:* Respaldar la configuración y deshabilitar PolicyKit en HPLIP:

```
cp -a /etc/hp/hplip.conf /etc/hp/hplip.conf.pre-fix
sed -i 's/^policy-kit=.*/policy-kit=0/' /etc/hp/hplip.conf
```

2. **Incompatibilidad de binario propietario (error \= 48):**  
   Al superar el bloqueo de pkit, el complemento binario falló por discrepancia de versiones y falta de librerías (unable to load library /usr/share/hplip/prnt/plugins/lj.so / Plugin version is not matching \- m\_Job initialization failed with error \= 48).

## **3\. Solución Definitiva: Driver Libre Foomatic (foo2zjs)**

Para evitar la dependencia de binarios propietarios desactualizados de HP, se implementa el controlador open-source printer-driver-foo2zjs.

### **3.1. Instalación y verificación del driver**

```
apt update
apt install -y printer-driver-foo2zjs

# Verificar que el modelo P1102w esté soportado en los PPD instalados
dpkg -L printer-driver-foo2zjs | grep -i 'P1102'
```

### **3.2. Obtención de la URI USB**

Identificar la ruta exacta del dispositivo conectado en CUPS:

```
lpinfo -v | grep -i -E 'HP|P1102'
```

*Salida esperada (ejemplo):* usb://HP/LaserJet%20Professional%20P%201102w?serial=000000000YJ6LM32PR1a

### **3.3. Creación de la cola de impresión**

Registrar la impresora, habilitarla (\-E), asignarle su URI y vincular el archivo PPD correspondiente:

```
lpadmin -p HP-P1102w-foo2zjs \
  -E \
  -v 'usb://HP/LaserJet%20Professional%20P%201102w?serial=000000000YJ6LM32PR1a' \
  -m 'foo2zjs:0/ppd/foo2zjs/HP-LaserJet_Pro_P1102w.ppd'
```

Establecer como impresora predeterminada del sistema:

```
lpadmin -d HP-P1102w-foo2zjs
```

## **4\. Gestión de Permisos y Pruebas de Funcionamiento**

### **4.1. Permisos para usuario estándar**

Añadir al usuario operativo a los grupos lp y lpadmin para gestionar colas sin otorgarle permisos de superusuario:

```
usermod -aG lp,lpadmin <usuario>
```

*(El usuario deberá cerrar su sesión actual y volver a iniciarla para aplicar los cambios).*

### **4.2. Validación e impresión de prueba**

```
# Verificar estado de la impresora y configuración
lpstat -p HP-P1102w-foo2zjs
lpoptions -p HP-P1102w-foo2zjs

# Enviar trabajo de prueba
echo "PRUEBA FOO2ZJS - HP LASERJET P1102W" | lp -d HP-P1102w-foo2zjs

# Monitorear cola de impresión
lpstat -o HP-P1102w-foo2zjs
```

## **5\. Comandos Rápidos de Diagnóstico (Cheat Sheet)**

En caso de incidentes futuros, ejecutar:

* systemctl status cups — Verifica si el demonio de impresión está activo.  
* lpstat \-t — Muestra el estado completo de colas y dispositivos.  
* journalctl \-u cups \-n 50 \--no-pager — Revisa los últimos 50 eventos del log de CUPS.