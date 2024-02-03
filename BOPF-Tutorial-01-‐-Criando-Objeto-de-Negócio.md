* Entre na transação BOBX e crie um objeto de negócio
* Coloca as informações conforme imagem

![image](https://github.com/vcd94xt10z/sap/assets/1169971/9dbe9f2a-9014-4dcd-92a4-fc01c1e37fdc)

* Configure o nó ROOT conforme imagem
* No campo Combined Structure coloque ZBO_SOHEADER_CS

![image](https://github.com/vcd94xt10z/sap/assets/1169971/62c7994f-8d2c-41a8-9c0d-232db90b1223)

Crie a estrutura de dados ZBO_SOHEADER_DS dando duplo clique, não esqueça de criar o elemento de dados ZBO_SOHEADER_SOID_E

![image](https://github.com/vcd94xt10z/sap/assets/1169971/4803d8ab-145f-44f0-9436-119ecf98ca81)

* Menu Extras > Generate Constant Interface
* Menu Extras > Generate Dictionary Elements
* Salve
* Menu Business Object > Check > Check & Correct
* Menu Business Object > Check > Check
* Menu Business Object > Check & Generate

* Na estrutura combinada de cada nó criado, o framework usa a estrutura de dados que você definiu e inclui os campos KEY, PARENT_KEY e ROOT_KEY que fazem parte do framework do BOPF

![image](https://github.com/vcd94xt10z/sap/assets/1169971/880658ad-36d8-4573-9366-dec91dfa2ae3)
