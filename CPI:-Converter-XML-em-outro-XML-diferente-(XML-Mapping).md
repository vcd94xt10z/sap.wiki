https://www.liquid-technologies.com/online-xml-to-xsd-converter

1) Tenha os dois XMLs que deseja trabalhar, o de origem e destino

2) Gere um XSD para cada XML, para utilizar no mapeamento. Esse arquivo pode ser gerado manualmente ou automaticamente pela ferramenta online da Liquid Technologies

3) Crie um Message Mapping e clique no botão Create

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/fcdb50d3-c333-415a-a959-571feda8e386" />

Dê um nome

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/283d7ef5-f65d-46a0-a4aa-6b3d6f255c35" />

Clique em Add Source Message  
<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/01592535-7e47-45d6-8418-c01c5af7935c" />

Upload from file system   
<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/0dba0bf9-7526-4ea3-8e89-385d5b52dd68" />

Faça o mesmo procedimento clicando no Add Target Message

Faça o mapeamento dos campos, arrastando da esquerda para a direita (origem para destino)

<img width="640" height="auto" alt="image" src="https://github.com/user-attachments/assets/bb246e38-4fe4-41a5-82eb-8d3b05c82d3f" />

Se o campo não possuir um mapeamento na origem, você tem algumas opções se clicar nesse ícone  
<img width="582" height="299" alt="image" src="https://github.com/user-attachments/assets/931984cd-4d96-4c0e-9604-a5af2b55b2cb" />

Exemplo: Atribuir uma constante: definir um valor fixo ou vazio para esse campo

<img width="707" height="146" alt="image" src="https://github.com/user-attachments/assets/b905a010-5013-48ba-a1a6-23987d160c30" />

Exemplo: Concatenar dois ou mais campos ou um campo e um valor estático, etc

<img width="1041" height="312" alt="image" src="https://github.com/user-attachments/assets/440f06c3-da5e-4be3-934d-45e20fcbe4c9" />

# Simulate
Após terminar o mapeamento, você pode testar clicando no botão Simulate, informando o XML origem e verificando como ficaria o XML destino após a simulação

Se precisar testar com uma servidor de testes, você pode usar o site https://beeceptor.com/
