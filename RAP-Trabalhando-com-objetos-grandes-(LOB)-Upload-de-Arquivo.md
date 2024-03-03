Crie uma tabela conforme modelo
```abap
@EndUserText.label : 'Anexo'
@AbapCatalog.enhancement.category : #NOT_EXTENSIBLE
@AbapCatalog.tableCategory : #TRANSPARENT
@AbapCatalog.deliveryClass : #A
@AbapCatalog.dataMaintenance : #RESTRICTED
define table zanexo_p001 {

  key client   : abap.clnt not null;
  key anexoid  : sysuuid_x16 not null;
  nome_arquivo : abap.char(120);
  tamanho      : abap.int4;
  mime         : abap.char(100);
  conteudo     : abap.rawstring(1024);

}
```

CDS View de interface
```abap
@Semantics.largeObject: {
  mimeType: '',
  fileName: '',
  contentDispositionPreference: #INLINE
}
conteudo_arquivo,
```

Na CDS View de Projeção (Define Projection View)

```abap
```

continuar....