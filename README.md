**FM - ZSD_PACKING_LIST**

<img width="1919" height="838" alt="image" src="https://github.com/user-attachments/assets/f5ed9825-da26-4914-8e1d-cdbdadce776b" />
<img width="1918" height="790" alt="image" src="https://github.com/user-attachments/assets/42f11bc5-bd36-41ec-9bfb-ec8816f66bd3" />
<img width="1914" height="832" alt="image" src="https://github.com/user-attachments/assets/6794fc02-5a0a-4e63-9acc-e5c452c4415f" />
<img width="1915" height="740" alt="image" src="https://github.com/user-attachments/assets/2e2b4b91-511a-482a-a745-3f0d8b11028f" />
<img width="1912" height="1018" alt="image" src="https://github.com/user-attachments/assets/93ce7e66-122d-45de-acb9-444d5381b351" />
<img width="1911" height="969" alt="image" src="https://github.com/user-attachments/assets/8bde7e8a-1127-4505-af7a-ae33f10bdece" />
<img width="1916" height="765" alt="image" src="https://github.com/user-attachments/assets/a2517a68-0851-4579-a0d6-1877505ae6b7" />


**Method - CALCULATE_TOTALS******

<img width="1913" height="741" alt="image" src="https://github.com/user-attachments/assets/484c489d-fe7a-49fb-a83d-39b330dca639" />

*   Total Prod net Weight
    cs_form-hdr-t_prodnetweight += <ls_items>-prodnetwgt. 

**GET_FOOTER_NOTE**

<img width="850" height="225" alt="image" src="https://github.com/user-attachments/assets/3eea938e-f870-491f-8f09-c69f89bf0571" />

Constants - 
lc_text1 TYPE tdobname VALUE 'ZSD_PACK_LIST_FT_DES',
*              id       TYPE tdid VALUE 'ST',
*              object   TYPE tdobject VALUE 'TEXT'. 

 "system language
    DATA(lv_langu) = cl_abap_syst=>get_language( ).
    ls_ops_des-name     = lc_text1.
    ls_ops_des-id       = id.
    ls_ops_des-language = lv_langu.
    ls_ops_des-object   = object.
    cs_form-hdr-footer_str2 = ls_ops_des. 
    
**Include - LZSD_PACKING_LISTF01( Perform - Prepare _print)**
<img width="1917" height="410" alt="image" src="https://github.com/user-attachments/assets/2ef5d566-bba0-4251-ad71-18948c7a562f" />
<img width="1911" height="413" alt="image" src="https://github.com/user-attachments/assets/d970ecf4-b9a3-4ad5-b1a1-b8a3055adb4d" />
ls_packing-prodnetwgt = ls_packing-prodnetwgt * ls_packing-mat_quan. 

**Structure - ZSD_PACKING_LIST_HDR**
<img width="1915" height="537" alt="image" src="https://github.com/user-attachments/assets/15e2a333-4918-457c-825c-fb0ba1c055e7" />
<img width="1880" height="103" alt="image" src="https://github.com/user-attachments/assets/fee78afc-d178-4ddf-9cfa-7f4077b1fa16" />

**Structure - ZSD_PACKING_LIST_ITM**
<img width="1907" height="139" alt="image" src="https://github.com/user-attachments/assets/169ce14e-23a2-4bbf-9b37-e8774b6aa2bf" />

**LZSD_PACKING_LISTTOP**
<img width="1785" height="390" alt="image" src="https://github.com/user-attachments/assets/68620428-dbcb-445d-a676-52229d798150" />

**Form Node**
<img width="2847" height="1230" alt="image" src="https://github.com/user-attachments/assets/ecfef10e-0373-4591-8dcb-4e25927e6c05" />












