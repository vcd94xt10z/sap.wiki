* Acesse BOBX
* Escolha seu nó
* Abra a classe que determina o SOID
* Modifique o método execute

```abap
DATA: ls_message TYPE symsg.

CLEAR ls_message.
ls_message-msgid = 'RSIWS'.
ls_message-msgno = '112'.
ls_message-msgty = 'S'.
ls_message-msgv1 = 'SO ID:'.
ls_message-msgv2 = '123'.

eo_message->add_message(
  is_msg = ls_message
  iv_node = is_ctx-node_key
  iv_key = lr_soheader_root->key
  iv_attribute = zif_soheader_c=>sc_node_attribute-root-soid
).
```