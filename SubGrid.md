# Agregar un Sub Grid a un Gris ya existente
1. Agregar en las configuraciones del grid que tiene un subgrid
<pre><code>  rowNum: 16,
  rowList: [16, 50, 100],
  sortname: 'id',
  subGrid: true,</code></pre>

2. Agregar en las configuraciones del grid la función que llamara al subGrid (showChildGridRenovationPluto)
<pre><code>  rowNum: 16,
  rowList: [16, 50, 100],
  sortname: 'id',
  subGrid: true,
  subGridRowExpanded: showChildGridRenovationPluto,
</code></pre>

3. Crear tu función que mostrará el grid
<pre><code>
function showChildGridRenovationPluto(parentRowID, parentRowKey) {
     var childGridID = parentRowID + "_table";
     var childGridPagerID = parentRowID + "_pager";

     // send the parent row primary key to the server so that we know which grid to show
     var childGridURL = "${h.url()}/renovation/loadDetails";
     childGridURL = childGridURL + "?id=" + encodeURIComponent(parentRowKey);

     // add a table and pager HTML elements to the parent grid row - we will render the child grid here
     $('#' + parentRowID).append('< table id=' + childGridID + '></table>< div id=' + childGridPagerID + ' class=scroll>< /div>');

     $("#" + childGridID).jqGrid({
          url: childGridURL,
          mtype: "GET",
          datatype: "json",
          page: 1,
          sortname: 'id',
          sortorder: "desc",
          colModel: [
                 {name: 'id',index: 'id', align: 'center',key:true,hidden: true, editable: false,edittype: 'text',editrules: {required: true},search:false},
                 {name: 'excel_id', index: 'excel_id',align: 'left',hidden: true, editable: true, edittype: 'text', editrules: {required: false}},
                 {name: 'imei', index: 'imei',align: 'left',hidden: true, width:90,editable: true, edittype: 'text', editrules: {required: false}},
                 {name: 'application_name',index: 'application_name',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'Status',index: 'status',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'Renovation Date',index: 'renovation_date',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'renovation_year',index: 'renovation_year',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'renovation_month',index: 'renovation_month',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'renovation_day',index: 'renovation_day',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'evidence',index: 'evidence',align: 'left',hidden: true,editable: true,editrules: {required: false}},
                 {name: 'ticket',index: 'ticket',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'observations',index: 'observations',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'Owner',index: 'owner',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'internal_id',index: 'internal_id',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
                 {name: 'Created',index: 'created',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
          ],
          loadonce: true,
          scroll:true,
          width: 500,
          height: 75,
          rowNum: 5,
          rowList: [5,10],
          pager: "#" + childGridPagerID,
          autowidth: true,                        
          });
}
</code></pre>

3. Cambiar las columnas del subgrid por las pertinentes
<pre><code>colModel: [
{name: 'id',index: 'id', align: 'center',key:true,hidden: true, editable: false,edittype: 'text',editrules: {required: true},search:false},
{name: 'excel_id', index: 'excel_id',align: 'left',hidden: true, editable: true, edittype: 'text', editrules: {required: false}},
{name: 'imei', index: 'imei',align: 'left',hidden: true, width:90,editable: true, edittype: 'text', editrules: {required: false}},
{name: 'application_name',index: 'application_name',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'Status',index: 'status',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'Renovation Date',index: 'renovation_date',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'renovation_year',index: 'renovation_year',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'renovation_month',index: 'renovation_month',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'renovation_day',index: 'renovation_day',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'evidence',index: 'evidence',align: 'left',hidden: true,editable: true,editrules: {required: false}},
{name: 'ticket',index: 'ticket',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'observations',index: 'observations',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'Owner',index: 'owner',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'internal_id',index: 'internal_id',align: 'left',hidden: true,editable: true,edittype: 'text',editrules: {required: false}},
{name: 'Created',index: 'created',align: 'left',hidden: false,editable: true,edittype: 'text',editrules: {required: false}},
],</code></pre>
4. Cambiar el url de carga de información del subGrid
<pre><code>var childGridURL = "${h.url()}/renovation/loadDetails";</code></pre>
5. Revisar endpoint de carga del subGrid
<pre><code>
    @expose('json')
    def loadDetails(self,**kw):
        filter = [('excel_id','eq',kw['id'])]
        return jqgridDataGrabber(Renovation, 'id', filter, kw).loadGrid()
</code></pre>
6. Revisar que se envia el ID del padre correcto
<pre><code>childGridURL = childGridURL + "?id=" + encodeURIComponent(parentRowKey);</code></pre>