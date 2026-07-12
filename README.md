# 📚 CachyOS + Omarchy Installation Guide

Guía completa para instalar CachyOS + Omarchy con drivers NVIDIA 580xx.

## 🖥️ Parte 1: Instalación de CachyOS (Particionado) (para dual boot)

### Esquema de particiones recomendado:

| Partición | Tamaño | Sistema de archivos | Punto de montaje |
|-----------|--------|--------------------|-----------------|
| `/boot`   | 4 GB   | FAT32              | `/boot`         |
| `/`       | 70-100 GB | Btrfs           | `/`             |
| `swap`    | 4-8 GB | swap               | swap            |

### Pasos en el instalador:

1. **Selecciona "Manual"** en particionado
2. **Crea partición `/boot`**:
   - Tamaño: 4 GB
   - Sistema: FAT32
   - Punto: `/boot`
3. **Crea partición raíz `/`**:
   - Tamaño: 70-100 GB
   - Sistema: Btrfs
   - Punto: `/`
4. **Crea swap** (opcional pero recomendado):
   - Tamaño: 4-8 GB
   - Sistema: swap
5. **Usuario**: `cachyuser` (o el que prefieras)
6. **Contraseñas**:
   - Usuario: `********`
   - Root: `********` (DIFERENTE de usuario)
   - LUKS: `********` (DIFERENTE de las anteriores)

---

## 🧰 Parte 2: Configuración inicial de CachyOS

### Actualizar sistema:

```bash
sudo pacman -Syu
```

### Instalar dependencias necesarias:

```bash
sudo pacman -S base-devel git wget curl dkms linux-headers linux-cachyos-headers
```

---

## 🎮 Parte 3: Drivers NVIDIA 580xx DKMS

### Eliminar drivers NVIDIA antiguos (si existen):

```bash
sudo pacman -Rns nvidia nvidia-dkms nvidia-utils lib32-nvidia-utils nvidia-settings
```

### Instalar drivers propietarios 580xx (recomendado para tu GPU):

```bash
# Instalar drivers propietarios 580xx
sudo pacman -S nvidia-580xx-dkms nvidia-580xx-utils nvidia-580xx-settings

# También instala las librerías 32-bit
sudo pacman -S lib32-nvidia-580xx-utils lib32-opencl-nvidia-580xx

# Utilidades adicionales
sudo pacman -S opencl-nvidia-580xx
```

### Reiniciar sistema:

```bash
sudo reboot
```

---

## 📶 Parte 4: Reconectar a Wi-Fi después de reboot

### Método 1: Reiniciar NetworkManager:

```bash
sudo systemctl restart NetworkManager
```

### Método 2: Apagar y encender networking:

```bash
nmcli networking off
sleep 2
nmcli networking on
```

### Método 3: Conectar a Wi-Fi específico:

```bash
# Listar redes disponibles
nmcli device wifi list

# Conectar
nmcli device wifi connect "TuRed" password "TuContraseña"
```

### Verificar conexión:

```bash
nmcli device status
ping -c 4 8.8.8.8
```

---

## 🚀 Parte 5: Instalar Omarchy

### Clonar repositorios:

```bash
# Clonar omarchy-on-cachyos
git clone https://github.com/mroboff/omarchy-on-cachyos

# Clonar omarchy DENTRO de omarchy-on-cachyos
cd omarchy-on-cachyos
git clone https://github.com/basecamp/omarchy
```

### Verificar estructura:

```bash
ls -la
# Debe mostrar: bin/, omarchy/, README.md
```

### Configurar permisos:

```bash
# Dar permisos de ejecución
cd bin
chmod +x install-omarchy-on-cachyos.sh
```

### Ejecutar instalador:

```bash
cd omarchy-on-cachyos/bin
./install-omarchy-on-cachyos.sh
```

---

## ⚠️ Parte 6: Configuración de usuarios

### IMPORTANTE - Usuarios diferentes:

| Sistema        | Usuario recomendado | Contraseña         |
|----------------|---------------------|--------------------|
| **CachyOS base** | `cachyuser`       | `********`         |
| **Omarchy**    | `puradevs`          | `********` (DIF.)  |

### NUNCA uses:
- ❌ El mismo usuario para CachyOS y Omarchy
- ❌ La misma contraseña para usuario y root
- ❌ La misma contraseña que LUKS

---

## ✅ Parte 7: Verificar instalación

### Verificar NVIDIA:

```bash
nvidia-smi
```

### Verificar Omarchy:

```bash
hyprctl version
cat /etc/os-release
```

### Reiniciar final:

```bash
sudo reboot
```

---

## 📝 Resumen de comandos:

```bash
# 1. Actualizar CachyOS
sudo pacman -Syu

# 2. Instalar dependencias
sudo pacman -S base-devel git wget curl dkms linux-headers linux-cachyos-headers

# 3. Instalar drivers NVIDIA 580xx
sudo pacman -S nvidia-580xx-dkms nvidia-580xx-utils nvidia-580xx-settings
sudo pacman -S lib32-nvidia-580xx-utils lib32-opencl-nvidia-580xx
sudo pacman -S opencl-nvidia-580xx

# 4. Reiniciar
sudo reboot

# 5. Reconectar Wi-Fi
sudo systemctl restart NetworkManager

# 6. Clonar repositorios
git clone https://github.com/mroboff/omarchy-on-cachyos
cd omarchy-on-cachyos
git clone https://github.com/basecamp/omarchy

# 7. Configurar permisos
chmod +x bin/install-omarchy-on-cachyos.sh

# 8. Instalar Omarchy
cd bin
./install-omarchy-on-cachyos.sh

# 9. Verificar
nvidia-smi
hyprctl version

# 10. Reiniciar
sudo reboot
```

---

## 🎯 Checklist final:

- [ ] Particiones FAT32 (/boot) + Btrfs (/)
- [ ] Usuarios diferentes para CachyOS y Omarchy
- [ ] Contraseñas diferentes (usuario, root, LUKS)
- [ ] Drivers NVIDIA 580xx DKMS instalados
- [ ] Wi-Fi reconectado después de reboot
- [ ] Carpetas omarchy dentro de omarchy-on-cachyos
- [ ] Permisos chmod +x configurados
- [ ] Instalador ejecutado correctamente
