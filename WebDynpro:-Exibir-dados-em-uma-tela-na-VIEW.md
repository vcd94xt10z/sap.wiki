Este artigo já considera que você tenha aplicação WebDynpro funcionando.

**Configurando seu COMPONENTCONTROLER**
1. Dê duplo clique no seu "COMPONENTCONTROLER"
2. Vá para aba "Context"
3. Clique com o direito dentro da árvore no nó "CONTEXT" e selecione "Create > Node"
4. Preencha os dados
* Node Name: ZKNA1
* Dictionary Structure: ZKNA1
* Singleton: Yes
* Cardinalidade: 0..n
* Selection: 0..1

![image](https://user-images.githubusercontent.com/1169971/155715470-c05a3336-04ca-4fe9-a862-cb4a579a2fb0.png)

5. Clique no botão "Add attributes from structure"
6. Selecione os campos que deseja exibir na tela e confirme

**Carregando dados**
1. Ainda no COMPONENTCONTROLLER, na aba "Methods", entre no método WDDOINIT
2. Insira o código fonte abaixo
```abap
method WDDOINIT.
  DATA: lt_zkna1     TYPE STANDARD TABLE OF zkna1,
        context_node TYPE REF TO if_wd_context_node.

  SELECT *
    FROM zkna1
    INTO TABLE lt_zkna1.

  IF sy-subrc = 0.
    context_node = wd_context->get_child_node( name = 'ZKNA1').
    context_node->bind_table( lt_zkna1 ).
  endif.
endmethod.
```

**Configurando sua VIEW**
1. Crie ou entre na view onde você deseja exibir a tabela
2. Na aba Context, mova o nó ZKNA1 do COMPONENTCONTROLLER para o nó CONTEXT da VIEW (drag and drop)
3. Na aba Layout, adicione um elemento Table para seu nó ROOT
4. Clique com o direito do Mouse no elemento Table e selecione "Create Binding"
5. Clique em "Context" e selecione o nó ZKNA1. Isso vai adicionar todos os campos
6. Clique no verde

**Adicionando sua VIEW na Janela**
1. Duplo clique na sua janela
2. Aba Window
3. Use Drag and Drop para adicionar sua VIEW na janela

**Teste**
1. Clique com o direito do mouse na sua aplicação
2. Selecione Test