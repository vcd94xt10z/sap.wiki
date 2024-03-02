Para deixar um campo de ID auto incrementado, siga os passos:

Na Behavior Definition de Interface, coloque as instruções destacadas

```abap
// indica que você vai definir a numeração
late numbering

// indica que o campo deve ser somente leitura, pois não é o usuário que vai digitar esse valor
field ( readonly ) Clienteid;

// após inserir as instruções, você deve clicar no aviso na linha do "create" para criar o método adjust_numbers
```

Método  
```abap
METHOD adjust_numbers.
    DATA: ld_maxid TYPE int4.

    SELECT SINGLE MAX( clienteid )
      FROM zcliente_p001
      INTO @ld_maxid.

    LOOP AT mapped-cliente REFERENCE INTO DATA(entity).
        ld_maxid = ld_maxid + 1.
        entity->Clienteid = ld_maxid.
    ENDLOOP.
  ENDMETHOD.
```

Pronto, ative tudo e tente cadastrar um novo registro, ao salvar, o número será gerado automaticamente
