```abap
DATA: lo_mgw_request_st TYPE REF TO /iwbep/cl_mgw_request.

lo_mgw_request_st ?= io_tech_request_context.
ld_cabecalho = lo_mgw_request_st->get_http_headers( campo = 'x-abc' ).
```