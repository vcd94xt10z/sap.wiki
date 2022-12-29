A transação ATC aponta os objetos que precisam ser analisados e caso necessário, ajustados para funcionarem no S4/HANA. Em muitos casos, não é necessário nenhum ajuste, você pode apenas inserir um pseudo comentário no código fonte, na linha onde a instrução com problema esta para que o ATC não liste novamente o objeto na próxima verificação.

Correções Semi Automáticas
Se você rodar o ATC no SAP GUI, não terá nenhuma assistência para fazer os ajustes, tudo deverá ser manual. Agora se você usar o Eclipse e rodar o ATC no objeto desejado, ele tem uma opção de "Quick Fix" que te diz como substituir o código. Nem todo o objeto tem esse recurso.

Algumas notas que podem te ajudar no ATC
https://launchpad.support.sap.com/#/notes/2436688
https://launchpad.support.sap.com/#/notes/2866977

Blogs
https://blogs.sap.com/2017/02/15/sap-s4hana-system-conversion-custom-code-adaptation-process/
https://blogs.sap.com/2018/10/02/semi-automatic-custom-code-adaptation-after-sap-s4hana-system-conversion/