A navegação entre as views, ou seja, redirecionar o usuário para determinadas URLs na aplicação funciona da seguinte forma.

Você precisa criar nas suas views Inbound Plugs e Outbound Plugs.

**Inbound Plugs**
São os plugs de entrada, para que outra view chegue na view atual

**Outbound Plugs**
São os plugs de saída, para você direcionar para outra view

**Para fazer esse mapeamento de navegação**
1. Adicione suas views dentro de uma janela
2. Para cada view, crie um Inbound Plug com o nome SCREEN
3. Para cada view, crie um Outbound Plug com o nome TO_LIST para enviar para a VIEW LIST
4. Para cada view, crie um Outbound Plug com o nome TO_FORM para enviar para a VIEW FORM
5. E assim por diante, seguindo o mesmo padrão
6. Selecione sua janela na arvore
7. Va para aba Window
8. Expanda toda sua arvore
9. Usando drag and drop, arraste cada Outbound Plug para o inbound plug da tela destino e confirme
10. Faça isso para todos os mapeamentos
11. Pronto, suas view já estão com toda a navegação configurada
11. Quando quiser direcionar o usuário para outra view, use a instrução, exemplo, dentro da ação de um botão

```abap
wd_this->fire_to_main_plg( ).
```
