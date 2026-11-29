
# Network Configuration

## 1. Información general

| Parámetro | Configuración |
|---|---|
| Laboratorio | LAB-0002-EternalBlue |
| Virtualizador | Oracle VirtualBox |
| Tipo de red | Internal Network |
| Dirección de red | 192.168.100.0/24 |
| Máscara de subred | 255.255.255.0 |
| Broadcast | 192.168.100.255 |
| DHCP | No utilizado |
| Acceso a Internet | No requerido |

## 2. Configuración IPv4

| Parámetro | Kali Linux | Windows 7 |
|---|---|---|
| Dirección IP | 192.168.100.10 | 192.168.100.20 |
| Máscara | 255.255.255.0 | 255.255.255.0 |
| Prefijo | /24 | /24 |
| Gateway | Sin configurar | Sin configurar |
| DNS | Sin configurar | Sin configurar |
| Asignación IP | Estática | Estática |

## 3. Configuración de VirtualBox

| Parámetro | Configuración |
|---|---|
| Adaptador | Adapter 1 |
| Modo de conexión | Internal Network |
| Nombre de red | Pendiente de documentar |
| Adaptadores adicionales | Verificar que estén deshabilitados |

## 4. Topología de red

```text
       Internal Network
       192.168.100.0/24
             |
    +--------+--------+
    |                 |
 Kali Linux        Windows 7
 192.168.100.10    192.168.100.20
```

## 5. Validación de la configuración

### Kali Linux

```bash
ip a
ip route
```

### Windows 7

```cmd
ipconfig /all
```

## 6. Consideraciones de seguridad

> [!IMPORTANT]
> El laboratorio debe permanecer aislado de Internet
> y de las redes de producción.

- Mantener ambas máquinas en la misma red interna.
- Evitar adaptadores en modo Bridged o NAT.
- Verificar que no existan rutas hacia redes externas.
- Conservar la configuración para futuras restauraciones.

## 7. Finalidad del archivo

Este archivo documenta la configuración de red
del laboratorio y facilita su reconstrucción,
mantenimiento y reproducibilidad.
