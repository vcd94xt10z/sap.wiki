Para recalcular a price dentro de uma exit do programa **SAPMV45A**, use o código abaixo.

O flag corresponde a mesma opção que você tem disponível dentro da VA01/VA02 ao recalcular a price de cabeçalho.

```abap
DATA: ld_zflag TYPE char1.
ld_zflag = 'C'.
PERFORM preisfindung_gesamt USING ld_zflag.
```