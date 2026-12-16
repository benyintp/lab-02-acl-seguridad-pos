# lab-02-acl-seguridad-pos
SEGURIDAD DE PREVENCION POR NIVELES DE "CAPAS"
# Lab 02: Endurecimiento de Red con ACLs Extendidas (Segmentación PCI-DSS)

Evolución del Lab 01 en Cisco Packet Tracer incorporando control de acceso en Capa 3 mediante una **ACL extendida nombrada (`BLOQUEAR_ADMIN_POS`)** en el router `ROUTER1`.

## Política de Seguridad Aplicada
| Origen | Destino | Acción | Justificación |
| :--- | :--- | :---: | :--- |
| `VLAN 10 (ADMIN)` | `VLAN 20 (POS_CAJAS)` | **DENY** | Proteger terminales de pago ante malware/accesos desde oficina |
| `VLAN 10 (ADMIN)` | `VLAN 30 (SOPORTE_TI)` | **PERMIT** | Mantener comunicación con mesa de ayuda |
| `VLAN 30 (SOPORTE_TI)` | `VLAN 20 (POS_CAJAS)` | **PERMIT** | Permitir soporte remoto y administración de cajas |

## Evidencia Técnica
- ACL aplicada en sentido entrante (`in`) sobre la subinterfaz origen (`G0/0.10`).
- Validación mediante `ping` bloqueado (`Destination host unreachable`) y contadores `(matches)` en `show access-lists`.
