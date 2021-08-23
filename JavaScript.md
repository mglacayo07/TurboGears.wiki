Update table depending on de selected item. 
<pre>
var lastrowId = 0; // last length on table
var addedItemsLength = 0; // items length that we are adding
function onSelectChange(){
     var data = [] //this will represent the array of information you want to add to the table
     var table = document.getElementById("tableID");
     for (var j = lastrowId; j > (lastrowId-addedItemsLength) ; j--) {
          table.deleteRow(j);
     }
     addedItemsLength = data.length;
     lastrowId = (table.rows.length-1) + addedItemsLength;
     
     if (addedItemsLength>0){
          for(var i = (table.rows.length); i < (lastrowId); i++{
              row = table.insertRow(i);
              var cell1 = row.insertCell(0);
              var cell2 = row.insertCell(1);
              cell1.innerHTML = "add any html item";
              cell2.innerHTML = "add any html item";
          }
     }
}
</pre>