Resize with the window
<pre>
$(window).on("resize", function () {
     var $grid= $("#jgGridID"), newWidth = $gridRetiredDevice.closest(".ui-jqgrid").parent().width();
     $grid.jqGrid("setGridWidth", newWidth, true);
});
</pre>
Reload Grid
<pre>
$('#jgGridID').trigger('reloadGrid');
</pre>
Add Row
<pre>
var ids = jQuery("#jgGridID").jqGrid('getDataIDs');
var array = [{id:ids.length+1,column_name:field_name,data:field_data}];
jQuery("#jgGridID").jqGrid('addRowData',ids.length+1,array[0]);
</pre>
Get selected row id
<pre>
var rowid = $('#jgGridID').jqGrid('getGridParam', 'selrow');
if(rowid != null){
     //HERE YOUR CODE rowid
}else{
     .alert("${_('No row selected')}", { autoClose:false,type: "warning"});
}
</pre>
Get selected row data
<pre>
var rowId = $('#jgGridID').jqGrid('getGridParam', 'selrow');
var rowData = $('#jgGridID').jqGrid('getRowData', rowId);
</pre>
Get data from selected IDs multiple grid
<pre>
var grid = $("#jgGridID");
var selectedIDs = grid.getGridParam("selarrrow");
for (var i = 0; i < selectedIDs.length; i++) {
     rowData = grid.jqGrid("getLocalRow", selectedIDs[i]);
     fields = rowData.id;
}
</pre>
Add top filter bar
<pre>
$("#jgGridID").jqGrid('filterToolbar',{stringResult: true,searchOnEnter : false});
</pre>
Delete row
<pre>
var gr = $("#jgGridID").jqGrid('getGridParam','selrow');
if( gr != null ) $("#jgGridID").jqGrid('delGridRow',gr,{reloadAfterSubmit:false});
else $.alert("No rows are selected",{autoclose:true,type:'warning',title:false});
</pre>
Reset Selection
<pre>
$("#jgGridID").jqGrid("resetSelection");
</pre>
</pre>
Reload jqGrid loaded by json
<pre>
$("#jgGridID").setGridParam({datatype:'json', page:1}).trigger('reloadGrid');
</pre>
