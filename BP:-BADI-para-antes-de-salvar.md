No BP, você pode usar algumas BADIs para salvar os dados, por exemplo:

## BUPA_FURTHER_CHECKS

Para pegar os dados dentro da BADI que não estão disponíveis via parâmetro, você pode usar o método abaixo, passando o nome da tabela
```abap
DATA: lt_knvp_old type table of knvp.
DATA: lt_knvp_new type table of knvp.

cvi_bdt_adapter=>get_table_data(
  exporting
    i_table_name = `KNVP`
  importing
    e_data_old = lt_knvp_old
    e_data_new = lt_knvp_new
).
```

# Funções para obter os dados do BP dentro da BADI

* BUP_MEMORY_*_GET  
* BUA_BUPA_ADRC_GET  
* BUP_BUPA_TAX_GET  
* BUA_BUPA_*_GET  
* BUP_BUPA_*_GET  

# Artigos relacionados  
https://ilakkiasabap.wordpress.com/2019/03/10/validation-bp-tcode-in-runtime/