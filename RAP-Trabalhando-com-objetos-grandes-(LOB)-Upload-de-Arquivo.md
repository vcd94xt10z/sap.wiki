Crie uma tabela com os campos:
* Nome do arquivo
* Tipo MIME
* Conteudo RAWSTRING

Na CDS View de interface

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