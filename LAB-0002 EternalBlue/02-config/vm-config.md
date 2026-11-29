
# Virtual Machine Configuration

## 1. Información general

| Parámetro | Configuración |
|---|---|
| Laboratorio | LAB-0002-EternalBlue |
| Categoría | Network Pentesting |
| Virtualizador | Oracle VirtualBox |
| Máquinas virtuales | 2 |
| Entorno | Virtual y aislado |

---

## 2. Máquina virtual — Kali Linux

| Parámetro | Configuración |
|---|---|
| Sistema operativo | Kali Linux |
| Función | Máquina de auditoría |
| Arquitectura | Pendiente de confirmar |
| Memoria RAM | Pendiente de documentar |
| Procesadores | Pendiente de documentar |
| Disco virtual | Pendiente de documentar |
| Adaptador de red | Internal Network |
| Dirección IPv4 | 192.168.100.10/24 |
| Formato de origen | Imagen virtual preconfigurada |

### Herramientas utilizadas

- Nmap.
- Metasploit Framework.
- Terminal de Linux.

### Fuente oficial

https://www.kali.org/get-kali/#kali-virtual-machines

---

## 3. Máquina virtual — Windows 7

| Parámetro | Configuración |
|---|---|
| Sistema operativo | Microsoft Windows 7 |
| Función | Máquina objetivo |
| Arquitectura | Pendiente de confirmar |
| Memoria RAM | Pendiente de documentar |
| Procesadores | Pendiente de documentar |
| Disco virtual | Pendiente de documentar |
| Adaptador de red | Internal Network |
| Dirección IPv4 | 192.168.100.20/24 |
| Formato de origen | OVA |

### Origen de la imagen

Máquina virtual preconfigurada proporcionada
como material de un curso de ciberseguridad.

**Archivo original:** `Windows 7.ova`

---

## 4. Instantáneas

| Parámetro | Configuración |
|---|---|
| Máquina virtual | Windows 7 |
| Nombre | Pre-Explotacion-MS17-010 |
| Finalidad | Recuperación del sistema |
| Estado | Creada |
| Restauración | Pendiente |

> [!NOTE]
> La instantánea permite recuperar el estado
> de Windows 7 anterior a las pruebas.

---

## 5. Almacenamiento y respaldos

Las imágenes virtuales originales se conservan
localmente dentro de la estructura CyberLab.

```text
CyberLab/
└── 01-Base-Images/
    ├── Linux/
    └── Windows/
```

Los archivos de las máquinas virtuales utilizadas
se almacenan localmente en el directorio VMs
del laboratorio.

---

## 6. Consideraciones de seguridad

> [!IMPORTANT]
> Las máquinas virtuales deben permanecer
> dentro de un entorno aislado y autorizado.

- No utilizar adaptadores en modo puente.
- Conservar las imágenes originales.
- Mantener puntos de recuperación.
- No publicar credenciales de acceso.
- No publicar discos virtuales ni archivos OVA.
- Restaurar el entorno después de las pruebas.

---

## 7. Documentación relacionada

- [Configuración de red](network-config.md)
- [Documentación del laboratorio](../01-docs/)
- [Evidencias](../03-evidence/)

---

## 8. Finalidad del archivo

Este documento conserva las configuraciones
de las máquinas virtuales utilizadas en el
laboratorio, facilitando su mantenimiento,
recuperación y reproducibilidad.
