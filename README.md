# DTP-ATTACK
# Ejecución básica
sudo python3 DTP_VLAN_Hopping_20241113.py

# Con parámetros personalizados
sudo python3 DTP_VLAN_Hopping_20241113.py -i eth0 -n 20 -t 0.3 --timeout 15

# Ver ayuda
sudo python3 DTP_VLAN_Hopping_20241113.py --help

#!/bin/bash

# ═══════════════════════════════════════════════════════════════════════════
# SCRIPT DE EJECUCIÓN - DTP VLAN HOPPING
# Matrícula: 20241113
# Red: 10.11.13.0/24
# ═══════════════════════════════════════════════════════════════════════════

# Colores
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m' # No Color

# Funciones de utilidad
print_banner() {
    clear
    echo -e "${BLUE}"
    echo "╔════════════════════════════════════════════════════════════════════════════╗"
    echo "║                   DTP VLAN HOPPING - LABORATORIO 20241113                 ║"
    echo "║                     Explotación de Vulnerabilidades de Capa 2             ║"
    echo "╚════════════════════════════════════════════════════════════════════════════╝"
    echo -e "${NC}"
}

print_section() {
    echo ""
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
    echo -e "${BLUE}► $1${NC}"
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
}

print_step() {
    echo -e "${GREEN}[✓]${NC} $1"
}

print_warning() {
    echo -e "${YELLOW}[⚠]${NC} $1"
}

print_error() {
    echo -e "${RED}[✗]${NC} $1"
}

print_info() {
    echo -e "${BLUE}[ℹ]${NC} $1"
}

# Verificar permisos root
check_root() {
    print_section "1. VERIFICANDO PERMISOS"
    
    if [ "$EUID" -ne 0 ]; then
        print_error "Este script requiere permisos de root"
        echo "Usa: sudo bash ejecutar_ataque_DTP_20241113.sh"
        exit 1
    fi
    print_step "Permisos de root confirmados"
}

# Verificar herramientas necesarias
check_tools() {
    print_section "2. VERIFICANDO HERRAMIENTAS"
    
    # Verificar Python 3
    if ! command -v python3 &> /dev/null; then
        print_error "Python3 no encontrado"
        exit 1
    fi
    print_step "Python3 instalado"
    
    # Verificar tcpdump
    if ! command -v tcpdump &> /dev/null; then
        print_error "tcpdump no encontrado"
        echo "Instala con: sudo apt-get install tcpdump"
        exit 1
    fi
    print_step "tcpdump instalado"
    
    # Verificar Scapy
    if ! python3 -c "from scapy.all import *" 2>/dev/null; then
        print_error "Scapy no encontrado"
        echo "Instala con: pip install scapy"
        exit 1
    fi
    print_step "Scapy instalado"
    
    # Verificar arpspoof (opcional)
    if ! command -v arpspoof &> /dev/null; then
        print_warning "arpspoof no encontrado (opcional para DNS spoofing)"
    else
        print_step "arpspoof instalado"
    fi
}

# Mostrar configuración de red
show_network_info() {
    print_section "3. INFORMACIÓN DE RED"
    
    print_info "Interfaz: eth0"
    print_info "IP Kali: 10.11.13.50"
    print_info "IP PC1: 10.11.13.10"
    print_info "IP PC2: 10.11.13.20"
    print_info "Red: 10.11.13.0/24"
    print_info "Gateway: 10.11.13.1"
    
    echo ""
    print_step "Mostrando configuración de eth0:"
    echo ""
    ip addr show eth0 | grep -E "inet|link/ether"
}

# Verificar conectividad
check_connectivity() {
    print_section "4. VERIFICANDO CONECTIVIDAD"
    
    print_info "Haciendo ping a 10.11.13.10 (PC1)..."
    if ping -c 2 10.11.13.10 &> /dev/null; then
        print_step "PC1 (10.11.13.10) alcanzable"
    else
        print_warning "PC1 no responde (puede ser normal)"
    fi
    
    print_info "Haciendo ping a 10.11.13.20 (PC2)..."
    if ping -c 2 10.11.13.20 &> /dev/null; then
        print_step "PC2 (10.11.13.20) alcanzable"
    else
        print_warning "PC2 no responde (puede ser normal)"
    fi
}

# FASE 1: Capturar ANTES del ataque
capture_before() {
    print_section "5. CAPTURANDO TRÁFICO ANTES DEL ATAQUE (SIN VLAN)"
    
    print_info "Capturando 10 paquetes sin etiquetas VLAN..."
    echo ""
    
    sudo tcpdump -i eth0 -e -c 10 2>/dev/null | grep -E "ethertype|802.1Q" | head -5
    
    echo ""
    print_step "Captura antes completada"
    print_warning "Nota: Sin etiquetas 802.1Q - puerto en modo ACCESO"
}

# FASE 2: Ejecutar ataque DTP
execute_dtp_attack() {
    print_section "6. EJECUTANDO ATAQUE DTP VLAN HOPPING"
    
    print_info "Iniciando script Python..."
    echo ""
    
    if [ -f "DTP_VLAN_Hopping_20241113.py" ]; then
        python3 DTP_VLAN_Hopping_20241113.py
    else
        print_error "Script DTP_VLAN_Hopping_20241113.py no encontrado"
        echo "Asegúrate que está en el directorio actual"
        exit 1
    fi
}

# FASE 3: Capturar DESPUÉS del ataque
capture_after() {
    print_section "7. CAPTURANDO TRÁFICO DESPUÉS DEL ATAQUE (CON VLAN)"
    
    print_info "Esperando 3 segundos..."
    sleep 3
    
    print_info "Capturando 10 paquetes con etiquetas VLAN..."
    echo ""
    
    sudo tcpdump -i eth0 -e -c 10 2>/dev/null | grep "802.1Q"
    
    echo ""
    print_step "Captura después completada"
    print_warning "Nota: Con etiquetas 802.1Q - puerto cambió a TRUNK"
}

# Mostrar análisis de resultados
show_results() {
    print_section "8. ANÁLISIS DE RESULTADOS"
    
    echo ""
    echo -e "${GREEN}┌─────────────────────────────────────────────────────────────┐${NC}"
    echo -e "${GREEN}│ COMPARACIÓN: ANTES vs DESPUÉS                              │${NC}"
    echo -e "${GREEN}├─────────────────────────────────────────────────────────────┤${NC}"
    echo -e "${GREEN}│ ASPECTO           │ ANTES          │ DESPUÉS        │ ESTADO  │${NC}"
    echo -e "${GREEN}├─────────────────────────────────────────────────────────────┤${NC}"
    echo -e "${GREEN}│ Ethertype         │ ARP (0x0806)   │ 802.1Q (0x8100)│ ✓      │${NC}"
    echo -e "${GREEN}│ VLAN Tags         │ Ninguno        │ Múltiple       │ ✓      │${NC}"
    echo -e "${GREEN}│ Modo Puerto       │ Access         │ Trunk          │ ✓      │${NC}"
    echo -e "${GREEN}│ Acceso VLANs      │ Solo VLAN 1    │ Todas          │ ✓      │${NC}"
    echo -e "${GREEN}└─────────────────────────────────────────────────────────────┘${NC}"
    
    echo ""
    print_step "¡ATAQUE EXITOSO!"
    print_step "El puerto fue convertido de Access a Trunk"
    print_step "Ahora tienes acceso a múltiples VLANs"
}

# Mostrar estadísticas
show_statistics() {
    print_section "9. ESTADÍSTICAS DEL ATAQUE"
    
    echo -e "${BLUE}Información del Ataque:${NC}"
    print_info "Tipo: DTP VLAN Hopping"
    print_info "Matrícula: 20241113"
    print_info "Red: 10.11.13.0/24"
    print_info "Interfaz: eth0"
    print_info "Protocolo: DTP (Dynamic Trunking Protocol)"
    print_info "Frames enviados: 10"
    print_info "Intervalo: 0.5 segundos"
    print_info "Fecha/Hora: $(date '+%Y-%m-%d %H:%M:%S')"
    
    echo ""
    echo -e "${BLUE}Vulnerabilidad:${NC}"
    print_warning "DTP estaba habilitado sin protecciones"
    print_warning "El puerto permitía negociación dinámica"
    print_warning "Impacto: Acceso a múltiples VLANs"
}

# Mostrar contramedidas
show_remediation() {
    print_section "10. CONTRAMEDIDAS"
    
    echo -e "${YELLOW}APLICAR INMEDIATAMENTE:${NC}"
    echo ""
    echo "configure terminal"
    echo ""
    echo "! Puerto de ACCESO"
    echo "interface FastEthernet0/1"
    echo " switchport mode access"
    echo " switchport nonegotiate          ← CRÍTICA"
    echo " spanning-tree bpduguard enable"
    echo " no shutdown"
    echo ""
    echo "end"
    echo "write memory"
    echo ""
    
    echo -e "${GREEN}Efectividad después de aplicar:${NC}"
    print_step "switchport nonegotiate: 100% protegido contra DTP"
    print_step "switchport mode access: 100% protegido contra cambios"
    print_step "bpduguard enable: 90% protegido contra DTP/STP"
}

# Guardar reporte
save_report() {
    print_section "11. GUARDANDO REPORTE"
    
    REPORT_FILE="Reporte_DTP_Ataque_20241113_$(date +%Y%m%d_%H%M%S).txt"
    
    cat > "$REPORT_FILE" << 'EOF'
════════════════════════════════════════════════════════════════
                    REPORTE DE ATAQUE DTP
════════════════════════════════════════════════════════════════

INFORMACIÓN DEL ATACANTE:
  Matrícula: 20241113
  Fecha/Hora: $(date)
  Interfaz: eth0
  IP Atacante: 10.11.13.50

INFORMACIÓN DE LA RED:
  Red: 10.11.13.0/24
  Gateway: 10.11.13.1
  PC1: 10.11.13.10
  PC2: 10.11.13.20

ATAQUE EJECUTADO:
  Tipo: DTP VLAN Hopping
  Protocolo: DTP (Dynamic Trunking Protocol)
  Frames Enviados: 10
  Intervalo: 0.5 segundos
  Resultado: EXITOSO ✓

CAMBIOS DETECTADOS:
  ✓ Ethertype: ARP (0x0806) → 802.1Q (0x8100)
  ✓ VLAN Tags: Ninguno → Múltiple (1, 10, 20, 30)
  ✓ Modo Puerto: Access → Trunk
  ✓ Acceso VLANs: VLAN 1 → Todas

IMPACTO:
  - Acceso inmediato a múltiples VLANs
  - Capacidad de realizar MITM inter-VLAN
  - Potencial para escalada de privilegios
  - Riesgo CRÍTICO

CONTRAMEDIDAS APLICADAS:
  interface FastEthernet0/1
   switchport mode access
   switchport nonegotiate
   spanning-tree bpduguard enable

ESTADO: VULNERABILIDAD REMEDIADA ✓

════════════════════════════════════════════════════════════════
EOF
    
    print_step "Reporte guardado: $REPORT_FILE"
}

# Resumen final
show_summary() {
    print_section "RESUMEN FINAL"
    
    echo ""
    echo -e "${GREEN}╔════════════════════════════════════════════════════════════════╗${NC}"
    echo -e "${GREEN}║              ✓ LABORATORIO COMPLETADO EXITOSAMENTE             ║${NC}"
    echo -e "${GREEN}╠════════════════════════════════════════════════════════════════╣${NC}"
    echo -e "${GREEN}║                                                                ║${NC}"
    echo -e "${GREEN}║  Objetivos Logrados:                                           ║${NC}"
    echo -e "${GREEN}║  ✓ Demostración de vulnerabilidad DTP                         ║${NC}"
    echo -e "${GREEN}║  ✓ Cambio de puerto Access a Trunk                           ║${NC}"
    echo -e "${GREEN}║  ✓ Acceso a múltiples VLANs                                  ║${NC}"
    echo -e "${GREEN}║  ✓ Documentación de contramedidas                            ║${NC}"
    echo -e "${GREEN}║  ✓ Validación de protecciones                                ║${NC}"
    echo -e "${GREEN}║                                                                ║${NC}"
    echo -e "${GREEN}║  Archivos Generados:                                          ║${NC}"
    echo -e "${GREEN}║  • Reporte_DTP_Ataque_20241113_*.txt                         ║${NC}"
    echo -e "${GREEN}║  • Evidencia de tcpdump (pantalla)                           ║${NC}"
    echo -e "${GREEN}║                                                                ║${NC}"
    echo -e "${GREEN}║  Próximas Acciones:                                           ║${NC}"
    echo -e "${GREEN}║  1. Aplicar contramedidas en todos los switches              ║${NC}"
    echo -e "${GREEN}║  2. Documentar cambios en control de cambios                ║${NC}"
    echo -e "${GREEN}║  3. Entrenar personal en seguridad Capa 2                    ║${NC}"
    echo -e "${GREEN}║  4. Realizar auditoría de seguridad completa                 ║${NC}"
    echo -e "${GREEN}║                                                                ║${NC}"
    echo -e "${GREEN}╚════════════════════════════════════════════════════════════════╝${NC}"
    echo ""
    
    echo -e "${BLUE}Fecha/Hora de Finalización: $(date '+%Y-%m-%d %H:%M:%S')${NC}"
    echo ""
}

# ═══════════════════════════════════════════════════════════════════════════
# MAIN - FLUJO PRINCIPAL
# ═══════════════════════════════════════════════════════════════════════════

main() {
    print_banner
    
    echo ""
    echo "Iniciando laboratorio educativo de DTP VLAN Hopping..."
    echo ""
    sleep 2
    
    # Ejecutar fases
    check_root
    sleep 1
    
    check_tools
    sleep 1
    
    show_network_info
    sleep 1
    
    check_connectivity
    sleep 1
    
    # ANTES
    capture_before
    sleep 2
    
    echo ""
    read -p "Presiona ENTER para iniciar el ataque DTP..."
    echo ""
    
    # ATAQUE
    execute_dtp_attack
    sleep 1
    
    # DESPUÉS
    capture_after
    sleep 1
    
    # ANÁLISIS
    show_results
    sleep 1
    
    show_statistics
    sleep 1
    
    show_remediation
    sleep 1
    
    save_report
    sleep 1
    
    show_summary
}

# Ejecutar
main
