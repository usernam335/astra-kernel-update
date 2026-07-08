# astra-kernel-update
# Изначальная версия ядра 6.1.90-1-generic




<img width="414" height="319" alt="astracore" src="https://github.com/user-attachments/assets/3925fe87-38bd-4fee-8125-0df5ba1fda8f" />

# УСТАНОВКА ВЕРСИИ ЯДРА 6.12

# 1. Открыть редактор файла с правами root:
    sudo nano /etc/apt/sources.list

# 2. Подключить зафиксированную ветку интернет-репозитория Astra Linux в файле /etc/apt/sources.list:
    deb https://dl.astralinux.ru/astra/frozen/1.8_x86-64/1.8.2/main-repository/ 1.8_x86-64 contrib main non-free non-free-firmware


<img width="1919" height="1027" alt="NANO" src="https://github.com/user-attachments/assets/d69907a1-6c7c-4f76-bbc8-1d9d8e94e955" />


    
    
# 3. Выполнить повторную синхронизацию файлов описаний пакетов с их источником: 
        sudo apt update


   <img width="1917" height="1023" alt="UPDATE" src="https://github.com/user-attachments/assets/6694d173-8840-4a04-ba90-0ec7264ed55b" />

        
# 4. Комманды для установки метапакетов ядра 6.12-generic или -hardened:
        sudo apt install linux-6.12
        sudo apt install linux-6.12-generic
        sudo apt install linux-6.12-hardened

        
  <img width="1923" height="1032" alt="INSTALL" src="https://github.com/user-attachments/assets/59b7bbdc-5352-4bd6-bd94-33b113347d21" />


# 5. После завершения установки перезагрузите систему, чтобы загрузиться с новым ядром:
      sudo reboot

# После перезагрузки проверяем версию ядра коммандой:
      uname -r


<img width="1280" height="750" alt="UNAME" src="https://github.com/user-attachments/assets/064b59e9-c6c9-42e3-9ef2-b7fcb630c0df" />

      
