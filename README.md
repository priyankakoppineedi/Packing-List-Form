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


**FM LOGIC**

FUNCTION zsd_packing_list.
*"----------------------------------------------------------------------
*"*"Local Interface:
*"  IMPORTING
*"     REFERENCE(IS_HEADER) TYPE  VBDKL
*"     REFERENCE(IT_ITEMS) TYPE  OPS_RVADDN01_VBDPL_T_PDF
*"     REFERENCE(IT_CONF_OUT) TYPE  TY_LESHP_PDF_CONF_OUT_PDF
*"  CHANGING
*"     REFERENCE(CS_FORM) TYPE  ZSD_PACKING_LIST
*"----------------------------------------------------------------------
* ---------------------------------------------------------------------*
* Development ID : ZDDE-00065149
* Functional Spec: ZFSE-00065148
* ---------------------------------------------------------------------*
* Description    : Form: Delivery prints
* ---------------------------------------------------------------------*
* The purpose of this development is to print the Packing List form    *
* for the Outbound delivery which contains the Handling unit details   *
* using Output type ZPL1.                                              *
* ---------------------------------------------------------------------*
*  Change Log:
* ---------------------------------------------------------------------*
*  Who        Date         CR            Text
*  SURYAGA2   23-JAN-2024  1100216792    Initial Development           *
*  SURYAGA2   22-FEB-2024  1100242386    Clear old values              *
*  SURYAGA2   27-MAR-2024  1100244278    Net wt, Mat Desc logic change *
*  SALAPGO1   11-APR-2025  1100264518    logic to get the posnr        *
*  GOVINAD2   07-Jul-2026  1100295571    Expiry date information       *
*  KADAMAK3   18-AUG-2026  1100289328    Added logic to fetch temp.    *
*                                        condition                     *
* ---------------------------------------------------------------------*

  DATA:
    lv_meabm TYPE meabm,
    lv_unit  TYPE gewei,
    lv_text  TYPE char20.

  DATA:lt_batch TYPE TABLE OF zsd_packing_list_batch,
       lt_itm   TYPE TABLE OF zsd_packing_list_itm.

  DATA: lt_ps_keys TYPE  /scwm/tt_ps_header_key,
        lt_object  TYPE /scwm/tt_ps_object,
        lc_sign    TYPE /scmb/sign VALUE 'I',
        lc_option  TYPE /scmb/option VALUE 'EQ'.


  CONSTANTS :lc_yes TYPE char3 VALUE 'YES',
             lc_no  TYPE char3 VALUE 'NO'.
  CLEAR:
    lt_packgroup,
    gs_hdr,
    gv_pack_mat.

  lt_items = it_items.
  lt_conf_out = it_conf_out.
  gs_hdr = cs_form-hdr.


  PERFORM get_mat_descr.
  PERFORM get_mat_cond.

  SELECT a~venum, a~exidv, a~vhilm, a~laeng, a~breit,
         a~hoehe, a~meabm, a~vpobjkey, a~brgew, a~ntgew,
         a~gewei_max, a~btvol, a~voleh, a~status, a~uevel,
         b~maktx
    FROM vekp AS a
    INNER JOIN makt AS b
      ON b~matnr = a~vhilm
      AND b~spras EQ @sy-langu
    INTO TABLE @DATA(lt_vekp)
    WHERE a~vpobjkey EQ @is_header-vbeln
    AND a~status NE @lc_deleted
    ORDER BY venum.
  IF sy-subrc EQ 0.

********************************************************
    SELECT a~matnr,
           a~brgew,
           a~gewei,
           b~vhilm,
           b~uevel
      FROM mara AS a
      INNER JOIN @lt_vekp AS b ON b~vhilm = a~matnr
      WHERE uevel IS NOT INITIAL
      AND vhilm IS NOT INITIAL
      INTO TABLE @DATA(lt_vhilm).
*****Take the BRGEW once and multiply by the count
*       DATA(lv_nested_hu_count) = lines( lt_vhilm1 ).
*      lv_nested_pmat_brgew = lv_nested_pmat_brgew * lv_nested_hu_count.

********************************************************


    lr_venum = VALUE #( FOR GROUPS venum OF ls_vekp IN lt_vekp
                        GROUP BY ls_vekp-venum
                            ( sign = 'I' option = 'EQ' low = venum ) ).

    SELECT a~venum, a~vepos, a~velin, a~vemng, a~vemeh,
           a~matnr, b~maktx, a~charg, a~werks, a~lgort,
           a~vbeln, a~posnr, c~ntgew AS netwgt,
           ( c~ntgew * a~vemng ) AS ntgew , c~gewei, c~brgew AS grosswgt,
           d~ntgew AS lips_ntgew, d~gewei AS lips_gewei,
           d~itm_comco,
           d~brgew,
           d~lfimg
    FROM vepo AS a
    INNER JOIN lips AS d
      ON d~vbeln = a~vbeln
      AND d~posnr = a~posnr
    INNER JOIN makt AS b
      ON b~matnr = a~matnr
      AND b~spras EQ @sy-langu
    INNER JOIN mara AS c
      ON c~matnr = a~matnr
    INTO TABLE @DATA(lt_vepo_all)
    WHERE venum IN @lr_venum.

    IF sy-subrc = 0.


* If Same HU is appearing multiple times due to batch split,
* then group the qty and weight per HU

      SELECT a~venum, SUM( a~vemng ) AS vemng, a~vemeh,
             a~matnr, a~maktx, a~charg, a~werks, a~lgort,
             a~vbeln, SUM( a~ntgew ) AS ntgew, a~gewei,
             SUM( a~lips_ntgew ) AS lips_ntgew, a~lips_gewei, a~itm_comco
      FROM @lt_vepo_all AS a
      INNER JOIN likp AS b
        ON b~vbeln = a~vbeln
      GROUP BY a~venum, a~vemeh, a~matnr, a~maktx, a~charg, a~werks, a~lgort,
               a~vbeln, a~gewei, a~lips_gewei, a~itm_comco
      INTO TABLE @DATA(lt_vepo).

      SELECT SINGLE a~matnr,
                    a~scm_matid_guid16
       FROM mara AS a
       INNER JOIN @lt_vepo AS b
       ON b~matnr = a~matnr
       INTO @DATA(lv_matid).
*       UP TO 1 ROWS.
*       ORDER BY matnr.
*      WHERE matnr = @lt_vepo-matnr.
*        ENDSELECT.

      ls_query-matnr_rng = VALUE #( FOR GROUPS matnr OF ls_vepo IN lt_vepo
                                    GROUP BY ls_vepo-matnr
                                    ( sign = 'I' option = 'EQ' low = matnr ) ).

      PERFORM read_pack_spec.
      "Packaging Material Description
      IF gv_pack_mat IS NOT INITIAL.
        cs_form-hdr-pack_mat = gv_pack_mat.
      ENDIF.

      LOOP AT lt_vekp ASSIGNING FIELD-SYMBOL(<ls_vekp>).

        <ls_vekp>-exidv = |{ <ls_vekp>-exidv ALPHA = OUT }|.

        PERFORM unit_conversion  USING 'KG'
                                 CHANGING <ls_vekp>-brgew
                                          <ls_vekp>-gewei_max.

        PERFORM unit_conversion  USING 'M3'
                                 CHANGING <ls_vekp>-btvol
                                          <ls_vekp>-voleh.

********
*        lt_vhilm = VALUE #( FOR ls_vekp IN lt_vekp
*                            WHERE ( uevel IS NOT INITIAL
*                            AND vhilm IS NOT INITIAL )
*                           ( ls_vekp-vhilm ) ).

********


        cs_form-hdr-t_volume += <ls_vekp>-btvol.

* All the HUs need to be packed in certain way
* This needs to be processed HU by HU ( Hence nested loop required
* As the logic is execued only for single delivery , no performance issues here

        LOOP AT lt_vepo ASSIGNING FIELD-SYMBOL(<ls_vepo>)
          WHERE venum = <ls_vekp>-venum.


          PERFORM unit_conversion  USING 'KG'
                                   CHANGING <ls_vepo>-ntgew
                                            <ls_vepo>-gewei.

          lv_meabm = <ls_vekp>-meabm.

          PERFORM unit_conversion  USING 'CM'
                                   CHANGING <ls_vekp>-laeng
                                            <ls_vekp>-meabm.

          <ls_vekp>-meabm = lv_meabm.
          PERFORM unit_conversion  USING 'CM'
                                   CHANGING <ls_vekp>-breit
                                            <ls_vekp>-meabm.

          <ls_vekp>-meabm = lv_meabm.
          PERFORM unit_conversion  USING 'CM'
                                   CHANGING <ls_vekp>-hoehe
                                            <ls_vekp>-meabm.

          CLEAR:
            ls_packgroup.

          ls_packspec = VALUE #( lt_packspec[ matnr = <ls_vepo>-matnr ] OPTIONAL ).
          IF ls_packspec IS NOT INITIAL.

            ls_packgroup-exidv = <ls_vekp>-exidv.
            ls_packgroup-brgew = <ls_vekp>-brgew.
****fallback conditions for Gross Weight.
            DATA(ls_lips_brgew) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ] OPTIONAL ).
            ls_packgroup-brgew = COND #( WHEN ls_packgroup-brgew IS NOT INITIAL "Brgew found in VEKP
                                                     THEN ls_packgroup-brgew
                                                     WHEN ls_lips_brgew-brgew IS NOT INITIAL " BRGEW found in LIPS
                                                     THEN ls_lips_brgew-brgew
                                                     ELSE <ls_vekp>-ntgew + ls_lips_brgew-grosswgt ).
            IF ls_packgroup-brgew IS NOT INITIAL AND ls_lips_brgew-gewei <> 'PC'.
              PERFORM unit_conversion
                USING    'KG'
               CHANGING ls_packgroup-brgew
                ls_lips_brgew-gewei.
            ENDIF.

*            IF ls_lips_brgew-brgew IS NOT INITIAL AND ls_lips_brgew-gewei <> 'PC'.
*              PERFORM unit_conversion
*                USING    'KG'
*               CHANGING ls_lips_brgew-brgew
*                ls_lips_brgew-gewei.
*            ENDIF.
*            ls_packgroup-brgew = COND #( WHEN ls_packgroup-brgew IS NOT INITIAL "Brgew found in VEKP
*                                         THEN ls_packgroup-brgew
*                                         WHEN ls_lips_brgew-brgew IS NOT INITIAL " BRGEW found in LIPS
*                                         THEN ls_lips_brgew-brgew
*                                         ELSE <ls_vekp>-ntgew + ls_lips_brgew-grosswgt ).

            ls_packgroup-vhilm = <ls_vekp>-maktx.
            ls_packgroup-dimensions = |{ TEXT-t05 } { <ls_vekp>-laeng COUNTRY = lv_land DECIMALS = 2 }/{
                                                      <ls_vekp>-breit COUNTRY = lv_land DECIMALS = 2 }/{
                                                      <ls_vekp>-hoehe COUNTRY = lv_land DECIMALS = 2 } { <ls_vekp>-meabm }|.
            ls_packgroup-pallet = |{ <ls_vekp>-maktx } ( { <ls_vekp>-laeng COUNTRY = lv_land DECIMALS = 2 }/{
                                                           <ls_vekp>-breit COUNTRY = lv_land DECIMALS = 2 }/{
                                                           <ls_vekp>-hoehe COUNTRY = lv_land DECIMALS = 2 } { <ls_vekp>-meabm } )|.
            ls_packgroup-matnr = <ls_vepo>-matnr.
            ls_packgroup-maktx = <ls_vepo>-maktx.
            ls_packgroup-werks = <ls_vepo>-werks.
            ls_packgroup-vbeln = <ls_vepo>-vbeln.
            ls_packgroup-itm_comco = <ls_vepo>-itm_comco.
*            ls_packgroup-ntgew = <ls_vepo>-ntgew.
****fallback conditions for Net Weight.
            DATA(ls_vepo_grosswtg) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ]-grosswgt OPTIONAL ).
            DATA(ls_lips_brgew1) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ]-ntgew OPTIONAL ).
*            DATA(lv_prod1) = VALUE #( lt_items[ vbeln = <ls_vepo>-vbeln ]-lfimg OPTIONAL ).
            DATA(lv_prod1) = VALUE #( lt_vepo_all[ vbeln = <ls_vepo>-vbeln ]-vemng OPTIONAL ).
            DATA(lv_sum_qty) = REDUCE vepo-vemng(
                                       INIT lv_sum1 = CONV vepo-vemng( 0 )
                                       FOR ls_sum_qty IN lt_vepo_all
                                       WHERE ( matnr = <ls_vepo>-matnr )
                                       NEXT lv_sum1 = lv_sum1 + ls_sum_qty-vemng ).
            DATA(lv_nested_pmat_brgew) = REDUCE mara-brgew(
                                       INIT lv_sum = CONV mara-brgew( 0 )
                                       FOR ls_mara IN lt_vhilm
                                       WHERE ( matnr = <ls_vekp>-vhilm )
                                       NEXT lv_sum = lv_sum + ls_mara-brgew ).

*            DATA(lt_vhilm2) = value #( FOR ls_vhilm1 IN lt_vhilm1
*                                       where ( vhilm = <ls_vekp>-vhilm )
*                                             (  ls_vhilm1 ) ).
*            DATA(lv_nested_hu_count) = lines( lt_vhilm2 ).
            DATA(lv_nested_hu_count) = REDUCE i( INIT lv_cnt = 0
                                                  FOR ls_vhilm IN lt_vhilm
                                                  WHERE ( vhilm = <ls_vekp>-vhilm )
                                                  NEXT lv_cnt = lv_cnt + 1 ).
            lv_nested_pmat_brgew = lv_nested_pmat_brgew * lv_nested_hu_count.

*            lv_total_ntgew = REDUCE ntgew( INIT lv_sum = CONV ntgew( 0 )
*                                                 FOR ls_vekp_sum IN lt_vekp
*                                                 WHERE ( vpobjkey = <ls_vekp>-vpobjkey AND
*                                                         status   = <ls_vekp>-status )
*                                                 NEXT lv_sum = lv_sum + ls_vekp_sum-ntgew ).
*            ls_packgroup-ntgew = COND #( WHEN lv_total_ntgew IS NOT INITIAL
*                                             THEN lv_total_ntgew
**                                         THEN ls_packgroup-ntgew
*                                             WHEN ls_lips_brgew1 IS NOT INITIAL " BRGEW found in LIPS
*                                             THEN ls_lips_brgew1
*                                           ELSE ( ls_vepo_grosswtg ) * lv_prod1 + lv_nested_pmat_brgew ).

            DATA(lv_lips_ntgew) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ]-ntgew OPTIONAL ).
            DATA(lv_lips_brgew) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ]-grosswgt OPTIONAL ).
            IF <ls_vekp>-ntgew IS NOT INITIAL.
              ls_packgroup-ntgew = <ls_vekp>-ntgew.
            ELSEIF  lv_lips_ntgew IS NOT INITIAL.
              ls_packgroup-ntgew = lv_lips_ntgew.
            ELSE.
              ls_packgroup-ntgew = ( lv_lips_brgew ) * lv_prod1 + lv_nested_pmat_brgew .
            ENDIF.


            IF lv_nested_pmat_brgew  IS INITIAL.

              ls_query-matnr_rng    = VALUE #( ( sign = lc_sign option = lc_option low = lv_matid-matnr ) ).
*        ls_matid-matid = conv /scwm/s_ps_content_query-matid( lv_matid ).
              CALL FUNCTION '/SCWM/API_PACKSPEC_GETLIST'
                EXPORTING
                  is_content_query = ls_query
                IMPORTING
                  et_ps_keys       = lt_ps_keys.

              IF lt_ps_keys IS NOT INITIAL.

                CALL FUNCTION '/SCWM/API_PACKSPEC_READ'
                  EXPORTING
                    it_ps_id  = lt_ps_keys
                  IMPORTING
                    et_object = lt_object.
              ENDIF.
              LOOP AT lt_object ASSIGNING FIELD-SYMBOL(<ls_object>).
                "level 2
                DATA(ls_levels) = VALUE #( <ls_object>-levels[ display_seq = '2' ] OPTIONAL ).
                IF ls_levels IS INITIAL.
                  lv_nested_pmat_brgew = CONV #( 0 ).
                  RETURN.
                ENDIF.

                DATA(lt_levels) = VALUE /scwm/tt_ps_level( FOR ls_level IN <ls_object>-levels
                                 ( ls_level ) ).
                DATA(lv_count) = lines( lt_levels ).
                DELETE lt_levels INDEX lv_count.

                SELECT a~brgew
                  FROM mara AS a
                  INNER JOIN @lt_levels AS b ON a~matnr = b~hu_mat
                  INTO TABLE @DATA(lt_hu_mat).
                IF lt_hu_mat IS NOT INITIAL.
                  lv_nested_pmat_brgew = REDUCE mara-brgew(
                                     INIT lv_sum = CONV mara-brgew( 0 )
                                     FOR ls_hu_mat IN lt_hu_mat
                                     NEXT lv_sum = lv_sum + ls_hu_mat-brgew ).
*                  ls_packgroup-ntgew = COND #( WHEN lv_total_ntgew IS NOT INITIAL
*                                             THEN lv_total_ntgew
*                                             WHEN ls_lips_brgew1 IS NOT INITIAL " BRGEW found in LIPS
*                                             THEN ls_lips_brgew1
*                                             ELSE ( ls_vepo_grosswtg ) * lv_prod1 + lv_nested_pmat_brgew ).


                  IF <ls_vekp>-ntgew IS NOT INITIAL.
                    ls_packgroup-ntgew = <ls_vekp>-ntgew.
                  ELSEIF  lv_lips_ntgew IS NOT INITIAL.
                    ls_packgroup-ntgew = lv_lips_ntgew.
                  ELSE.
                    ls_packgroup-ntgew = ( lv_lips_brgew ) * lv_prod1 + lv_nested_pmat_brgew .
                  ENDIF.
                ENDIF.
              ENDLOOP.
            ENDIF.""added
***********************************************************************************************************ntgew
            DATA(ls_lips_netwgt) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ] OPTIONAL ).
            IF ls_lips_netwgt IS NOT INITIAL AND ls_lips_netwgt-gewei <> 'PC'.
              PERFORM unit_conversion
               USING    'KG'
              CHANGING ls_lips_netwgt-netwgt
               ls_lips_netwgt-gewei.
            ENDIF.



            DATA(lv_lips_lfimg) = VALUE #( lt_vepo_all[ venum = <ls_vekp>-venum ]-vemng OPTIONAL ).

            ls_packgroup-prodnetwgt = ls_lips_netwgt-netwgt. """ PROD net weight

            ls_packgroup-charg = <ls_vepo>-charg.
            ls_packgroup-vemng = <ls_vepo>-vemng.
            ls_packgroup-vemeh = <ls_vepo>-vemeh.
            IF ls_packspec-lvl1 IS NOT INITIAL.
              ls_packgroup-lvl1 = <ls_vepo>-vemng DIV ls_packspec-lvl1.
              ls_packgroup-lvl2 = <ls_vepo>-vemng MOD ls_packspec-lvl1.
            ENDIF.
            ls_packgroup-hu_mat_text = ls_packspec-hu_mat_text.

            IF <ls_vepo>-vemng GE ls_packspec-full_pal. " Full PAL

              ls_packgroup-sort = 0.
              ls_packgroup-group = '1'.
            ELSE.
              IF ls_packgroup-lvl2 = 0.
                ls_packgroup-group = '2'.               " Partial PAL Full Box
                ls_packgroup-sort = ls_packgroup-lvl1.  " Club Partial PAL with same Nr of Boxes together

              ELSE.
                ls_packgroup-group = '3'.               " Partial PAL Partial Box
              ENDIF.
            ENDIF.

            DATA(ls_vepo_all) = VALUE #( lt_vepo_all[ venum = <ls_vepo>-venum charg = <ls_vepo>-charg matnr = <ls_vepo>-matnr ] OPTIONAL ).
            IF sy-subrc EQ 0.
              ls_packgroup-posnr = ls_vepo_all-posnr.
            ENDIF.

            lt_packgroup = VALUE #( BASE lt_packgroup ( ls_packgroup ) ).

*            ENDIF."""commented
*            lt_packgroup = VALUE #( BASE lt_packgroup ( ls_packgroup ) ).
          ENDIF.
        ENDLOOP.
      ENDLOOP.
    ENDIF.
  ENDIF.

  SORT lt_packgroup BY matnr group sort exidv.

  CLEAR:
    lt_packing,
    lt_pack_items.

  LOOP AT lt_packgroup ASSIGNING FIELD-SYMBOL(<ls_map>)
      GROUP BY ( matnr = <ls_map>-matnr )
      ASSIGNING FIELD-SYMBOL(<ls_pack_group>).

** FULL PALLET

    LOOP AT GROUP <ls_pack_group> ASSIGNING FIELD-SYMBOL(<ls_pack_member>)
    WHERE group = '1'.
      lt_pack_items = VALUE #( BASE lt_pack_items ( <ls_pack_member> ) ).
    ENDLOOP.

    PERFORM prepare_print.

** PARTIAL PALLET, FULL BOXES
*  i. if number of boxes in Partial Pallets are same
*     then those pallets need to be clubbed together
* ii. else print in seperate section

    LOOP AT GROUP <ls_pack_group> ASSIGNING <ls_pack_member>
        WHERE group = '2'.
      IF line_exists( lt_pack_items[ lvl1 = <ls_pack_member>-lvl1 ] ).
        lt_pack_items = VALUE #( BASE lt_pack_items ( <ls_pack_member> ) ).
      ELSE.
        PERFORM prepare_print.
        lt_pack_items = VALUE #( ( <ls_pack_member> ) ).
      ENDIF.
    ENDLOOP.

    PERFORM prepare_print.

** PARTIAL PALLET, PARTIAL BOXES

    LOOP AT GROUP <ls_pack_group> ASSIGNING <ls_pack_member>
    WHERE group = '3'.

      lt_pack_items = VALUE #( ( <ls_pack_member> ) ).
      PERFORM prepare_print.
    ENDLOOP.
  ENDLOOP.

  cs_form-itm = lt_packing.

* Get Net weight from Delivery Header
  cs_form-hdr-t_netwght = is_header-ntgew.
  lv_unit = is_header-gewei.

  PERFORM unit_conversion  USING 'KG'
                                  CHANGING cs_form-hdr-t_netwght
                                           lv_unit.
  IF it_items IS NOT INITIAL.
    DATA(ls_item) = it_items[ 1 ].
    IF ls_item  IS NOT INITIAL.
      DATA(lv_werks)  = ls_item-werks.
    ENDIF.
  ENDIF.

  gt_vepo = VALUE #( FOR ls_vepo IN lt_vepo
                   ( CORRESPONDING #( ls_vepo ) ) ).
  PERFORM get_preference_text USING    is_header
                                       lv_werks
                              CHANGING cs_form-hdr-text.
  IF gt_batch[] IS NOT INITIAL AND cs_form-hdr-text IS NOT INITIAL.
    lt_itm = cs_form-itm[] .
    IF lt_itm IS NOT INITIAL.
      LOOP AT lt_itm ASSIGNING FIELD-SYMBOL(<fs_ls_itm>).
        CLEAR:lt_batch[].
        lt_batch[] =   <fs_ls_itm>-batch.
        IF lt_batch[] IS NOT INITIAL.
          LOOP  AT  lt_batch  ASSIGNING FIELD-SYMBOL(<fs_ls_batch>).
            DATA(ls_batch_data) = VALUE #( gt_batch[ charg = <fs_ls_batch>-charg ] OPTIONAL ).
            IF ls_batch_data IS NOT INITIAL.
              IF ls_batch_data-text EQ lc_yes.
                lv_text = TEXT-002.
              ELSEIF ls_batch_data-text EQ lc_no.
                lv_text = TEXT-003.
              ENDIF.
              CLEAR :ls_batch_data.
              IF lv_text IS NOT INITIAL.
                <fs_ls_batch>-country = |{ <fs_ls_batch>-country } { lv_text }|.
              ENDIF.
            ENDIF.
          ENDLOOP.
          <fs_ls_itm>-batch = lt_batch[].
        ENDIF.
      ENDLOOP.
      cs_form-itm[] = lt_itm[] .
    ENDIF.
  ENDIF.
ENDFUNCTION.













