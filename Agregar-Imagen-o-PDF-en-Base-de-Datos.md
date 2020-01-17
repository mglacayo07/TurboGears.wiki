### Paso 1. Definir en nuestra tabla el campo que será la imagen
<pre><code>
class TicketFiles(DeclarativeBase):
    __tablename__ = 'ticket_files'
    id_tconfig = Column(Integer, primary_key=True) <b>#Llave primaria</b>
    data_type = Column(Unicode(10)) <b>#Tipo de la extensión del archivo</b>
    data = Column(LargeBinary(length=(2 ** 32) - 1)) <b>#archivo</b>
</code></pre>
### Paso 2. Crear Formulario donde se subirá el archivo
<pre><code>
< form id="addFileTicketFormVenus">
    < input hidden type="text" id="ticket_id" value='${id}' >
    < fieldset>
        < table style="width:100%">
            < tr>
                < td style="width:30%">
                    ${_('Name')}:
                < /td>
                < td>
                    < input type="text" maxlength="40" id="venus_addfile_name" style="width: 20%">
                < /td>
            < /tr>
            < tr style="height: 10px">
                < td>< /td>
            < /tr>
            < tr>
                < td style="width:30%" >
                    ${_('Add File')}:
                < /td>
                < td >
                    < input type="file" >
                < /td>
            < /tr>              
        < /table>
    < /fieldset>
< /form></code></pre>
### Paso 3. Crear en python el endpoint que llamará el formulario
<pre><code>
    @expose('json')
    def addFile(self, **kw):      
        dialogtemplate = render_template(kw, "mako", 'pythonvenus.templates.tickets.forms.add_file')
        return dict(dialogtemplate=dialogtemplate)
</code></pre>
### Paso 4. Crear el Botón en el jqgrid que abrirá el Dialogo
<pre><code>
                grid.navButtonAdd(grid_pager,
                {
                    buttonicon: "ui-icon-image",
                    title: "${_('Add File')}",
                    caption: "${_('Add File')}",
                    position: "first",
                    onClickButton: function(){
                        addFileVenusTicket(rowID)
                    }
                });
</code></pre>
### Paso 5. Poner el div en el cual se creara el dialogo arriba de la tabla del jqgrid
<pre><code>< div id="dialogTicketVenus4" title="${_('Close Ticket')}"></div></code></pre>
### Paso 6. Crear la función que abrirá el dialogo con el formulario
<pre><code>
    function addFileVenusTicket(rowID) {
                $.ajax({
                        type: "GET",
                        url: '${h.url()}/ticket/addFile?id='+rowID,
                        contentType: "application/json; charset=utf-8",
                        data: { },
                        success: function(parameterdata) {
                            //Insert HTML code
                            $( "#dialogTicketVenus4" ).html(parameterdata.dialogtemplate);
                            $("#dialogTicketVenus4").show();
                        },
                        error: function() {
                            $.alert("${_('Error accessing server')} /ticket/addFile",{type: "danger"});
                        },
                        complete: function() {
                        }
                    });
                    var ContDialog = $( "#dialogTicketVenus4" ).dialog({
                            autoOpen: false,
                            height: Math.round(window.innerHeight*.5),
                            width: Math.round(window.innerWidth*.6),
                            modal: true,
                            title: "${_('Add File')}",
                            dialogClass: "noclose",
                            closeOnEscape: false,
                            buttons: {
                                "${_('Add')}": function() {
                                    var input = document.querySelector('input[type=file]');
                                    file = input.files[0];
                                    var name = $('#venus_addfile_name').val();
                                    var formData = new FormData();
                                    formData.append("image", file);
                                    var request = new XMLHttpRequest();
                                    request.open("POST", '${h.url()}/ticket/saveFile');
                                    request.send(formData);
                                    request.onload  = function() {
                                    var response = JSON.parse(request.responseText);
                                    if (response.error == "ok"){
                                        $.alert("${_('File Saved')}",{type: "success"});
                                        $('#jqGridTicketVenus').trigger( 'reloadGrid' );
                                        ContDialog.dialog( "close" );
                                    }else{
                                        $.alert(response.error,{type: "warning"});
                                    }
                                };
                                },
                                "${_('Close')}": function() {
                                    ContDialog.dialog( "close" );
                                    $('#addFileTicketFormVenus').html("");
                                    $('#dialogTicketVenus4').html("");
                                }
                            },
                            close: function() {
                                $('#addFileTicketFormVenus').html("");
                                $('#dialogTicketVenus4').html("");
                            }
                        });
                    ContDialog.dialog( "open" );
            }</code></pre>
### Paso 7. Crear en endpoint donde se guardara la imagen
<pre><code>
    @expose('json')
    def saveFile(self, **kw):
        if kw["image"] == "undefined":
            return dict(error="Archivo obligatorio")
        if kw["name"] == "":
            return dict(error="Nombre obligatorio")

        fileitem = kw["image"]
        if fileitem.file:
            fileName = fileitem.filename
            if fileName.find(".png") > 0 or fileName.find(".jpeg") > 0 or fileName.find(".jpg") > 0 or fileName.find(".doc") > 0 or fileName.find(".PDF") > 0 or fileName.find(".DOC") > 0 or fileName.find(".pdf") > 0:
                ftyoe = ""
                if fileName.find(".png") > 0 or fileName.find(".jpeg") > 0 or fileName.find(".jpg") > 0:
                    ftyoe = "image"
                if fileName.find(".doc") > 0 or fileName.find(".DOC") > 0:
                    ftyoe = "doc"
                if fileName.find(".pdf") > 0 or fileName.find(".PDF") > 0:
                    ftyoe = "pdf"
                image = TicketFiles()
                image.module_name = kw['name']
                image.data = fileitem.file.read()
                image.data_type = ftyoe
                DBSession.add(image)
                DBSession.flush()
            else:
                return dict(error="Archivo obligatorio de tipo PNG, JPEG, DOC, PDF")
        return dict(error="ok")
</code></pre>

### EXTRA
Si quiere saber cómo leer un archivo guardado en la base de datos [click aquí](https://github.com/dwimLacayo/pythonTurbogears/wiki/4.-Visualizar-una-imagen-desde-la-base-de-datos)