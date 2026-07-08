# astra-kernel-update
Изначальная версия ядра 6.1.90-1-generic




<img width="414" height="319" alt="astracore" src="https://github.com/user-attachments/assets/3925fe87-38bd-4fee-8125-0df5ba1fda8f" />

                                                            # УСТАНОВКА ВЕРСИИ ЯДРА 6.12

# 1. Подключить зафиксированную ветку интернет-репозитория Astra Linux, для этого в файле /etc/apt/sources.list добавить строки: 
    **deb https://dl.astralinux.ru/astra/frozen/1.8_x86-64/1.8.2/main-repository/ 1.8_x86-64 contrib main non-free non-free-firmware**
    
# 2. # Выполнить повторную синхронизацию файлов описаний пакетов с их источником: 
        **sudo apt update**
        
# 3. Комманды для установки метапакетов ядра 6.12-generic или -hardened:
        **sudo apt install linux-6.12**
        **sudo apt install linux-6.12-generic**
        **sudo apt install linux-6.12-hardened**
