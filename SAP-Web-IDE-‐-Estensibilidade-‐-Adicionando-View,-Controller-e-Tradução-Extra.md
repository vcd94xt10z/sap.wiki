1) Crie um projeto de extensão

2) Estenda uma View com cópia da View original

![image](https://github.com/user-attachments/assets/7070abb3-c0e3-4c1a-bfab-de274c82a6e2)

3) Adicione um botão

![image](https://github.com/user-attachments/assets/bfa339fd-c400-4ce5-8d4e-cfd3450fe2a6)

4) Estenda o controller da mesma View com cópia do Controller original

![image](https://github.com/user-attachments/assets/8cd54dc0-d5db-45f5-9d63-ba2b69e0c5aa)

5) Descomente o método onInit e crie a rota e target no final. Depois crie o método para o evento do novo botão

![image](https://github.com/user-attachments/assets/1a690718-78b4-417d-ae5a-496547a40272)

6) Crie uma nova View

![image](https://github.com/user-attachments/assets/e8e60fd7-6e3e-430b-80fd-80acefb2527a)

![image](https://github.com/user-attachments/assets/0555450c-9ad6-44ae-ac28-07b3db66064b)

![image](https://github.com/user-attachments/assets/4be43fc5-9cb2-4887-a681-d09b298d2617)

7) Uma view e um controller serão criados

![image](https://github.com/user-attachments/assets/4b498389-0bd1-4f4a-9e9c-7c0beee88fda)

8) Modifique a View a vontade

![image](https://github.com/user-attachments/assets/b77fde3e-703d-420f-8d35-39870309fadb)

9) Modifique o Controller a vontade

![image](https://github.com/user-attachments/assets/689f6745-7a05-46b0-af07-32ab8a46c736)

10) Teste

![image](https://github.com/user-attachments/assets/61a76d75-71e0-4fa2-bea3-b2a03ad7ee59)

11) Clique no botão "Visualizar"

![image](https://github.com/user-attachments/assets/21b075fc-5cdd-447e-b060-3d30ad30ff05)

12) O App vai para a nova view. Depois clique em Voltar

![image](https://github.com/user-attachments/assets/2eedb009-e899-41c9-95ad-85ca94f62638)

13) O App volta para a rota desejada

![image](https://github.com/user-attachments/assets/72bc5e9d-8c0c-497c-ba99-19a3ec5891e4)

14) Copie e modifique o arquivo de tradução original

![image](https://github.com/user-attachments/assets/3ff907fd-d1ff-4854-9114-a003ec9aa4c6)

15) Modifique o método onInit do Controller estendido e adicione as linhas conforme imagem

```javascript
// textos
var i18nModel = new sap.ui.model.resource.ResourceModel({bundleUrl: "i18n/i18n.properties"});
this.getOwnerComponent().setModel(i18nModel,"i18n");
```

![image](https://github.com/user-attachments/assets/5f4ef4cb-089f-48ee-9573-7a965ea13dec)

16) Teste

![image](https://github.com/user-attachments/assets/47a22ed2-5ab6-42a6-9357-b1fbd7759706)

![image](https://github.com/user-attachments/assets/e81bb8e4-292a-40f6-884b-baa7a3aff169)

