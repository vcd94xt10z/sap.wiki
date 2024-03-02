Para usar um GUID único gerado automaticamente pelo framework, siga os passos

Na tabela de banco de dados, use o elemento de dados sysuuid_x16 
```abap
key logid  : sysuuid_x16 not null;
```

Na Behavior Definition de Interface
```abap
field ( numbering : managed, readonly ) Logid;
```

Pronto, dessa forma, sua aplicação vai gerar um campo somente leitura que ao salvar, vai gerar um GUID automaticamente