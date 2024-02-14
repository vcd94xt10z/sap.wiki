- Clique com o direito na sua view e crie um Behavior Definition
- Implementation type: Managed

```abap
projection;
//strict ( 2 );

define behavior for Z003_ZC_CLIENTE alias Cliente
{
  use create;
  use update;
  use delete;
}
```
- salve e ative