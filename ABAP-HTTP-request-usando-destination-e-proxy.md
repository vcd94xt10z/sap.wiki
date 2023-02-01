Crie a destination na transação SM59, conforme exemplo

![image](https://user-images.githubusercontent.com/1169971/216052601-4895f50b-7c92-4ae1-bc71-8748f01e9eb8.png)

Copie o código abaixo e mude apenas a URI e a destination conforme exemplo

```abap
REPORT zteste.

" URL exemplo
" https://www4.bcb.gov.br/download/fechamento/20221201.csv
DATA: ld_uri      TYPE string.
DATA: ld_response TYPE string.

BREAK-POINT.
ld_uri = '/download/fechamento/20221201.csv'.
PERFORM download USING ld_uri CHANGING ld_response.
BREAK-POINT.

FORM download USING ud_uri CHANGING cd_data.
  DATA: ld_uri    TYPE string.
  DATA: lo_client TYPE REF TO if_http_client.

  ld_uri = ud_uri.
  TRANSLATE ld_uri TO LOWER CASE.

  cl_http_client=>create_by_destination(
    EXPORTING
      destination                = 'MINHA_DESTINATION'
    IMPORTING
      client                     = lo_client
    EXCEPTIONS
      argument_not_found         = 1
      destination_not_found      = 2
      destination_no_authority   = 3
      plugin_not_active          = 4
      internal_error             = 5
      oa2c_set_token_error       = 6
      oa2c_missing_authorization = 7
      oa2c_invalid_config        = 8
      oa2c_invalid_parameters    = 9
      oa2c_invalid_scope         = 10
      oa2c_invalid_grant         = 11
      others                     = 12
  ).

  IF sy-subrc <> 0.
   MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
      WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
  ENDIF.

  cl_http_utility=>set_request_uri(
    request = lo_client->request
    uri     = ld_uri
  ).

  lo_client->request->set_content_type(
    EXPORTING
      content_type = 'multipart/mixed; boundary=BOUNDARY'
  ).

  lo_client->request->set_header_field(
    name = '~request_method'
    value = 'GET'
  ).

  lo_client->request->set_header_field(
    name  = 'Content-Type'
    value = 'text/xml; charset=utf-16').

  lo_client->request->set_header_field(
    EXPORTING
      name  = 'Accept-Charset'
      value = 'ISO-8859-1,utf-8;q=0.7,*;q=0.7'
  ).

  CALL METHOD lo_client->request->set_formfield_encoding
    EXPORTING
      formfield_encoding = lo_client->request->co_encoding_url.

  CALL METHOD lo_client->send
    EXCEPTIONS
      http_communication_failure = 1
      http_invalid_state         = 2
      http_processing_failed     = 3
      OTHERS                     = 4.

  IF sy-subrc NE 0.
    MESSAGE ID sy-msgid TYPE sy-msgty NUMBER sy-msgno
      WITH sy-msgv1 sy-msgv2 sy-msgv3 sy-msgv4.
  ENDIF.

  CALL METHOD lo_client->receive
    EXCEPTIONS
      http_communication_failure = 1
      http_invalid_state         = 2
      http_processing_failed     = 3
      OTHERS                     = 4.

  cd_data = lo_client->response->get_cdata( ).

  lo_client->close( ).
ENDFORM.
```