Para deixar um campo de ID auto incrementado, siga os passos:

Na Behavior Definition de Interface, coloque as instruções destacadas

```abap
// indica que você vai definir a numeração cedo
early numbering

// indica que o campo deve ser somente leitura, pois não é o usuário que vai digitar esse valor
field ( readonly ) Clienteid;

// após inserir as instruções, você deve clicar no aviso na linha do "create" para criar o método earlynumbering_create
```

Exemplo  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/57b11a36-f766-4de2-843d-6f022f867595)

Método  
```abap
METHOD earlynumbering_create.
    DATA: ld_maxid TYPE int4.

    SELECT SINGLE MAX( clienteid )
      FROM zcliente_p001
      INTO @ld_maxid.

    LOOP AT entities INTO DATA(entity).
        ld_maxid = ld_maxid + 1.
        mapped-cliente = VALUE #( ( %cid = entity-%cid Clienteid = ld_maxid ) ).
    ENDLOOP.
  ENDMETHOD.
```

Pronto, ative tudo e tente cadastrar um novo registro, ao salvar, o número será gerado automaticamente
