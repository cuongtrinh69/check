#!/bin/bash

# Lấy thông tin hệ thống
OS=$(uname -o)
KERNEL=$(uname -r)
ARCH=$(uname -m)
CPU=$(lscpu | grep "Model name" | sed 's/Model name:\s*//')
CORES=$(nproc)
RAM_TOTAL=$(free -h --si | awk '/Mem:/ {print $2}')
RAM_USED=$(free -h --si | awk '/Mem:/ {print $3}')
DISK_USED=$(df -h --total | grep total | awk '{print $3}')
DISK_TOTAL=$(df -h --total | grep total | awk '{print $2}')
HOSTNAME=$(hostname)

# Lấy IP + Location từ API
IP=$(curl -s ifconfig.me)
LOCATION=$(curl -s ipinfo.io/city)
COUNTRY=$(curl -s ipinfo.io/country)

# In ra "neofetch" phiên bản tự chế
echo -e "\033[1;36m=============================="
echo -e "   $(whoami)@$HOSTNAME"
echo -e "==============================\033[0m"
echo -e "OS        : $OS"
echo -e "Kernel    : $KERNEL"
echo -e "Arch      : $ARCH"
echo -e "CPU       : $CPU ($CORES cores)"
echo -e "RAM       : $RAM_USED / $RAM_TOTAL"
echo -e "Disk      : $DISK_USED / $DISK_TOTAL"
echo -e "IP        : $IP"
echo -e "Location  : $LOCATION, $COUNTRY"
echo -e "\033[1;36m==============================\033[0m"
