É possível usar parâmetros na CDS View e criar campos automaticamente na tela usando List Report

## View de Interface
Crie uma table function 
```abap
@EndUserText.label: 'Table Function CV_CLIENTE'
define table function ZI_CV_CLIENTE
with parameters 
  IP_DATA_INI : dats,
  IP_DATA_FIM : dats
returns {
    MANDT: abap.clnt;
    ID: abap.int4;
    NOME: abap.char(40);
}
implemented by method ZCL_TF_CV_CLIENTE=>GET_DATA;
```

## Classe
Crie uma classe para retornar os dados. Uma conversão de data foi necessária porque a data chega YYYYMMDD porém o parâmetro aceita o formato YYYY-MM-DD
```abap
class ZCL_TF_CV_CLIENTE definition
  public
  final
  create public .

public section.
  interfaces IF_AMDP_MARKER_HDB .

  CLASS-METHODS get_data for table function ZI_CV_CLIENTE.
protected section.
private section.
ENDCLASS.

CLASS ZCL_TF_CV_CLIENTE IMPLEMENTATION.
    METHOD get_data by database function for hdb language sqlscript.
        DECLARE ld_data1 NVARCHAR( 12 );
        DECLARE ld_data2 NVARCHAR( 12 );

        ld_data1 := TO_VARCHAR( IP_DATA_INI,'YYYY-MM-DD' );
        ld_data2 := TO_VARCHAR( IP_DATA_FIM,'YYYY-MM-DD' );

        return SELECT "MANDT", "ID", "NOME
    FROM "_SYS_BIC"."PACOTE/CV_CLIENTE"
    (
      PLACEHOLDER."$$IP_DATA_INI$$" => :ld_data1,
      PLACEHOLDER."$$IP_DATA_FIM$$" => :ld_data2
    );
    ENDMETHOD.
ENDCLASS.
```

## View de Consumo

```abap
@AccessControl.authorizationCheck: #NOT_REQUIRED
@EndUserText.label: 'Consumo da View ZI_CV_CLIENTE'
@Metadata.allowExtensions: true
define root view entity ZC_CV_CLIENTE
with parameters
    @EndUserText.label: 'Data Inicial'
    @Environment.systemField: #SYSTEM_DATE
    IP_DATA_INI: dats,
    
    @EndUserText.label: 'Data Final'
    @Environment.systemField: #SYSTEM_DATE
    IP_DATA_FIM: dats 
as select from ZI_CV_CLIENTE( 
    IP_DATA_INI: $parameters.IP_DATA_INI, 
    IP_DATA_FIM: $parameters.IP_DATA_FIM 
)
{
    key ID,
    NOME
}
```

## Metadata Extension
```abap
@Metadata.layer: #CUSTOMER

@UI: {
  headerInfo: { 
    typeName: 'Relatório de Cliente',
    typeNamePlural: 'Relatório de Cliente',
    title: { 
        type: #STANDARD,
        label: 'ID',
        value: 'ID'
    },
    description: {
        value: 'ID'
    }
  }   
}
annotate entity ZC_CV_CLIENTE
    with 
{
    @UI.facet: [{ 
        id: 'ID',
        purpose: #STANDARD,
        type: #IDENTIFICATION_REFERENCE,
        label: 'ID Cliente',
        position: 10
    }]

    @UI: { 
        lineItem: [{ position: 10, label: 'ID Cliente' }],
        identification: [{ position: 10, label: 'ID Cliente' }],
        selectionField: [{ position: 10 }]
    }
    ID;
    
    @UI: { 
        lineItem: [{ position: 20, label: 'Nome' }],
        identification: [{ position: 20, label: 'Nome' }],
        selectionField: [{ position: 20 }]
    }
    NOME;
}
```

## Service Definition
```abap
@EndUserText.label: 'SD para CV_ORDEM_DIGITADA_N'
define service ZSD_CV_ORDEM_DIGITADA_N {
  expose ZC_CV_ORDEM_DIGITADA_N;
}
```

## Service Binding
ODataV2 UI

Crie um App Fiori Elements usando o List Report. A entidade que será escolhida, vai terminar com "Set".

Ao testar o App, vai aparecer dois parâmetros obrigatórios que representam os parâmetros da view.

No app, vai aparecer algo como nessa imagem

![image](https://github.com/user-attachments/assets/a2a668e3-c3b3-4ebf-abb5-84e89eacb6a0)


Tutorial alternativo ensina como fazer
https://community.sap.com/t5/technology-blogs-by-members/sap-fiori-list-report-utilizing-cds-view-with-parameters/ba-p/13500626