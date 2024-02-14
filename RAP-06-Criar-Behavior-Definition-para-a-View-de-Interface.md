- Clique com o direito na sua view e crie um Behavior Definition 
- Implementation type: Managed

```abap
managed implementation in class zbp_003_zi_cliente unique;
//strict ( 2 );

define behavior for Z003_ZI_CLIENTE alias Cliente
persistent table z003_zcliente
lock master
authorization master ( instance )
//etag master <field_name>
{
  create;
  update;
  delete;

  field ( numbering: managed, readonly ) Clienteid;

  mapping for z003_zcliente {

    Clienteid = clienteid;
    Nome      = nome;
    BirthDate = birth_date;
    Zipcode   = zipcode;
    Street    = street;
    HouseNum  = house_num;
    Latitude  = latitude;
    Longitude = longitude;
  }
}
```

- Salve e ative
- Crie a classe zbp_003_zi_cliente, salve e ative