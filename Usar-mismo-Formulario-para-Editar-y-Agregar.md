1. Crear Botón de editar en el grid
<pre><code>
gridSUNApps.navButtonAdd(grid_pagerSUNApps,
                    {
                        buttonicon: "ui-icon-pencil",
                        title: "${_('Edit')}",
                        caption: "${_('Edit')}",
                        position: "first",
                        onClickButton: function(id){
                            var rowId = gridSUNApps.jqGrid('getGridParam','selrow');
                            if (rowId != null){
                                doDoubleClickVenusStore(rowId)
                            }else{
                                $.alert("${_('No row selected')}",{type:"warning"});
                            }
                        }
                    });
}</code></pre>
2. Crear el botón de Agregar
<pre><code>
gridStore.navButtonAdd(grid_pagerStore,
                {
                    buttonicon: "ui-icon-plus",
                    title: "${_('Add')}",
                    caption: "${_('Add')}",
                    position: "first",
                    onClickButton: function(){
                        doDoubleClickVenusStore(0)
                    }
                });
</code></pre>
3. Crear la función que llama el template
<pre><code>
            function doDoubleClickVenusStore(rowId) {
                    $.ajax({
                        type: "GET",
                        url: '${h.url()}/store/form?id='+rowId,
                        contentType: "application/json; charset=utf-8",
                        data: { },
                        success: function(parameterdata) {
                            //Insert HTML code
                            $( "#dialogStoreVenus" ).html(parameterdata.dialogtemplate);
                            $("#dialogStoreVenus").show();
                            
                        },
                        error: function() {
                            $.alert("${_('Error accessing server')} /store/form",{type: "danger"});
                        },
                        complete: function() {
                        }
                    });

                    var ContDialog = $( "#dialogStoreVenus" ).dialog({
                            autoOpen: false,
                            height: Math.round(window.innerHeight*.45),
                            width: Math.round(window.innerWidth*.35),
                            modal: true,
                            buttons: {
                                "${_('Add')}": function() {
                                    alert("CODIGO PARA GUARDAR");
                                },
                                "${_('Close')}": function() {
                                    $('#StoreFormVenus')[0].reset();
                                    ContDialog.dialog( "close" );
                                }
                            },
                            close: function() {
                                $('#StoreFormVenus')[0].reset();
                            }
                        });
                    ContDialog.dialog( "open" );
            }
</code></pre>
4. Crear endpoint para abrir el formulario. Validar si el ID enviado es 0 o es un id que si existe
<pre><code>
    @expose('json')
    def form(self, **kw):
        if kw['id'] == "0":
            kw['handler'] = Store()
        else:
            kw['handler'] = DBSession.query(Store).filter_by(store_id=kw['id']).first()
        dialogtemplate = render_template(kw, "mako", 'pythonvenus.templates.inventory.forms.store_form')
        return dict(dialogtemplate=dialogtemplate)
</code></pre>
5. Crear formulario con los datos del formulario
<pre><code>
< form id="StoreFormVenus">
    < input hidden type="text" id="venusStore_id" value='${id}'>
        < table style="width:100%">
            < tr>
                < td>
                    ${_('Name')}:
                < /td>
                < td colspan="5">
                    < input type="text" id="venusStore_store_name" maxlength="100" name="venusStore_store_namet" value='${handler.store_name}' required>
                < /td>
            < /tr>
            < tr style="height: 10px">
                < td></td>
            < /tr>
            < tr>
                < td>
                    ${_('Description')}:
                < /td>
                < td colspan="5">
                    < textarea rows="3" id="venusStore_description" maxlength="150" name="venusStore_description" cols="20">${handler.description}</textarea>
                < /td>
            </tr>            
        < /table>
        < input type="text" hidden id="venusStore_internal_id" name="venusStore_internal_id" value='${internal_id}'>
< /form>
</code></pre>
5. Crear endpoint de guardado de información
<pre><code>
    @expose('json')
    def save(self,**kw):
        if kw['id'] == "0":
            handler = Store()
            i = 0
        else:
            handler = DBSession.query(Store).filter_by(store_id=kw['id']).first()
            i = 1
        handler.store_name = kw['store_name']
        handler.description = kw['description']
        if i == 0:
            DBSession.add(handler)
        DBSession.flush()
        return dict(error="ok",id=handler.store_id)
</code></pre>