# 🚀 Instrucciones del Proyecto - Configuración Integral de Red

## 📝 Instrucciones Originales del Laboratorio

### 🎯 Objetivo General

Implementar una infraestructura de red corporativa segura y escalable con conectividad entre múltiples sedes.

---

## 📋 Especificaciones Técnicas

### 🔧 Requisitos de Configuración

#### 1. **DIRECCIONAMIENTO Y ENRUTAMIENTO**

- ✅ Gran parte de la topología se encuentra direccionada con IPv4/IPv6
- ✅ Habilitar protocolo estado de enlace
- ✅ Configurar interfaces pasivas según corresponda
- ✅ Autenticar protocolo estado de enlaces

#### 2. **SEGURIDAD DE CAPA 2**

- ✅ Los SW deben tener seguridad de puerto por aprendizaje con un máximo de 2 MAC
- ✅ Violación de puerto restrict
- ✅ Implementar mecanismos de estabilización de STP
- ✅ Debe aplicar control de tormenta que no supere el 20%
- ✅ Interfaces de equipos finales no deben solicitar más de 3 IP por minuto

#### 3. **VPN Y CONECTIVIDAD SEGURA**

- ⚠️ Implemente Easy VPN donde red 192.168.20.0/24 tenga acceso seguro a 192.168.10.0/24
- ⚠️ Utilice parámetros a elección
- ⚠️ Comprobar funcionamiento de VPN de Acceso Remoto
- ✅ Comprobar conectividad completa en la topología

---

## 🗂️ Estructura de Entregables Esperados

### 🔩 COMPONENTES A CONFIGURAR

#### **Routers:**

- [ ] RA - Sede Central (Router principal)
- [ ] RB - Sucursal (Router secundario)
- [ ] RC - Sucursal Remota
- [ ] L3-1 - Switch Capa 3

#### **Switches:**

- [ ] SWA - Switch VLAN10
- [ ] SWC - Switch VLAN20
- [ ] SWD - Switch VLAN40

#### **Redes:**

- [ ] 192.168.10.0/24 - VLAN10 (Sede Central)
- [ ] 192.168.20.0/24 - VLAN20 (Sucursal)
- [ ] 192.168.30.0/24 - VLAN30 (Switch L3)
- [ ] 192.168.40.0/24 - VLAN40 (Switch Acceso)
- [ ] 192.168.12.0/24 - Enlace WAN RA-RB
- [ ] 192.168.23.0/24 - Enlace WAN RB-RC

---

## 🛠️ Configuraciones Específicas por Etapa

### **ETAPA 1: CONFIGURACIÓN DE ENRUTAMIENTO**

# Objetivo: Establecer conectividad base

- Configurar direcciones IPv4/IPv6 en todas las interfaces
- Implementar OSPFv2 y OSPFv3 en área 0
- Definir Router-IDs únicos
- Configurar interfaces pasivas
- Verificar conectividad end-to-end

### ETAPA 2: AUTENTICACIÓN OSPF

# Objetivo: Segurar protocolos de enrutamiento

- Habilitar autenticación MD5 para OSPFv2
- Habilitar autenticación para OSPFv3
- Utilizar clave consistente en toda la topología
- Verificar vecindades autenticadas

### ETAPA 3: SEGURIDAD DE CAPA 2

# Objetivo: Proteger switches de acceso

- Port Security: máximo 2 MACs por puerto
- Violación: modo restrict
- STP: PortFast + BPDU Guard
- Storm Control: límite 20% broadcast
- Rate limiting: 3 DHCP requests/minuto

### Etapa 4: DHCP y DHCP Snooping

# Objetivo: Servicios DHCP seguros

- Crear VLANs 10, 20, 40
- Configurar pools DHCP en RA y RB
- Implementar DHCP Snooping en switches
- Configurar puertos trust
- Limitar rate de requests DHCP

### Etapa 5: EasyVPN

# Objetivo: Conectividad segura entre sedes

- Configurar Easy VPN entre RA y RB
- Asegurar tráfico 192.168.20.0/24 → 192.168.10.0/24
- Utilizar parámetros a elección
- Comprobar funcionamiento VPN
- Verificar conectividad segura

### ✅ Criterios de Aceptación

# CONECTIVIDAD

- Ping exitoso entre todos los dispositivos finales
- Tablas de enrutamiento OSPF completas
- Vecindades OSPF estables

# SEGURIDAD

- Port Security activo en puertos de acceso
- Autenticación OSPF funcionando
- DHCP Snooping bloqueando servidores no autorizados
- Storm Control limitando tráfico broadcast

# SERVICIOS

- Clients obteniendo IP via DHCP
- Comunicación inter-VLAN funcionando
- Servicios de red accesibles

# VPN

- Túnel Easy VPN establecido
- Tráfico entre redes 10.0 y 20.0 cifrado
- Conectividad segura verificada
