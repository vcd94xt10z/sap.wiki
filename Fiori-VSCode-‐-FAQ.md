## Software desatualizado
É recomendado sempre usar software atualizado no desenvolvimento como o Node.js, VSCode e as extensões do VSCode. Muitas vezes o App esta dando pau porque alguma coisa esta faltando ou desatualizada.

## Erro no Preview
Alguma vezes você vai dar preview no App, o VSCode abre uma janela no navegador mas fica em branco, porque ele não conseguiu carregar os arquivos javascript necessários. 

Possíveis causas:
* No arquivo ui5.yaml, ignore os erros
```abap
ignoreCertErrors: true
```

* Passe vazio na versão ou passe uma versão válida do SAPUI5
<img width="435" height="346" alt="image" src="https://github.com/user-attachments/assets/b7406d7f-a5e8-47d0-ab53-e8f42e70780c" />  

* Reforçando que cada tipo de preview usa um arquivo de configuração yaml diferente  
<img width="453" height="98" alt="image" src="https://github.com/user-attachments/assets/bc87af75-f2f4-4d33-9810-51f0990ba9b3" />  
<img width="833" height="215" alt="image" src="https://github.com/user-attachments/assets/be410066-b0ff-440f-bcf7-2877c0f7f5bd" />

## Erro The "ControlABC" class can't have an empty ID attribute when flexEnabled is "true" in manifest.json.
Esse erro pode ser suprimido modificando a configuração sap.ui5.flexEnabled de true para false no arquivo manifest.json

## Preview do App no idioma desejado VSCode
Edite o arquivo package.json e procure a parte de scripts. 
Modifique o script "start" ou outro que desejar e adicione o parâmetro 
```json
sap-ui-language=pt-BR

// Exemplo
"start": "fiori run --open \"test/flp.html?sap-ui-language=pt-BR#app-preview\"",
```


