Welcome to the doc wiki!
# my node

`
var headers = [{id:"select",width:50,type:"ch",align:"left",sort:"str",value:"选择"},
`
`
        function deleteSel(){
            var checkedRows = myGrid.getCheckedRows(0);
            var chkRowIds = checkedRows.split(",");
            for(id in chkRowIds){
                myGrid.deleteRow(chkRowIds[id]);
            }
        }
`