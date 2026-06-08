Se você esta no VSCode tentando criar um App Fiori e na hora de configurar o Data Source, recebe esse erro  

<img width="782" height="477" alt="image" src="https://github.com/user-attachments/assets/1eec61d5-31a9-4cfd-812c-e60eff49de7f" />

"The system URL is using an unknown or invalid security certificate."

# Resumo de como resolver rápido e fácil  

Abra o MS-DOS e digite o comando

```dos
setx NODE_TLS_REJECT_UNAUTHORIZED "0"
```

<img width="525" height="213" alt="image" src="https://github.com/user-attachments/assets/b0977542-7af9-466c-b5cd-a45c30777738" />

Feche e abra o VSCode e tente novamente

<img width="788" height="644" alt="image" src="https://github.com/user-attachments/assets/e937fe48-7957-4c25-82a8-ffcf9fd7cb8b" />

# Documentação oficial da SAP sobre o tema  
https://github.com/SAP-samples/fiori-tools-samples/blob/main/misc/sslcerts/README.md  
https://github.com/SAP-samples/fiori-tools-samples/tree/main/misc/sslcerts  