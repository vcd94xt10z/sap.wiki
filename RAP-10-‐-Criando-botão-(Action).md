Modifique os objetos

Anotação  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/2f28bdf4-ffd2-4867-a42f-527e7f8d00f3)  

Behavior Definition  
![image](https://github.com/vcd94xt10z/sap/assets/1169971/835617e6-1190-42bf-8f13-84d3c9846ac4)  

![image](https://github.com/vcd94xt10z/sap/assets/1169971/3d9e98a0-66d9-4c05-b237-4a0eedd37e90)  

Crie um novo método na classe (clique no aviso)  

```abap
METHOD admitir.
  MODIFY ENTITIES OF zi_aluno_vcd IN LOCAL MODE
  ENTITY Aluno
  UPDATE
  FIELDS ( Status )
  WITH VALUE #( FOR key in keys ( %tky = key-%tky Status = 'X' ) )
  FAILED failed
  REPORTED reported.
  
  READ ENTITIES OF zi_aluno_vcd IN LOCAL MODE
  ENTITY Aluno
  ALL FIELDS WITH CORRESPONDING #( keys )
  RESULT DATA(alunos).
  
  result = VALUE #( FOR aluno in alunos ( %tky = aluno-%tky %param = aluno ) ).
ENDMETHOD.
```

- teste

