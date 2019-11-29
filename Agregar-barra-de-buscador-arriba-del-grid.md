1. Editar la clase de jqgrid.mak y cambiar la función de loadGrid con el siguiente código 
<pre><code>    def loadGrid(self):
        if self.kw['_search']=='false':
            selectedpage = int(self.kw['page'])
            dynamic_filtered_query_class = DynamicFilter(self.kw['sord'],self.kw['sidx'],query=None, model_class=self.model,filter_condition=self.filter)
            themodel = dynamic_filtered_query_class.return_query()
            pageIndex = int(self.kw['page']) - 1
            pageSize = int(self.kw['rows'])
            totalRecords = themodel.count()
            #print("Total Records:{}".format(totalRecords))
            totalPages = int(math.ceil(totalRecords / float(pageSize)))
            offset = (pageIndex) * pageSize
            window = themodel.offset(offset).limit(pageSize)
            records=[]
            fields=[]
            for rw in window:
                for columnlist in rw.__table__.columns:
                    #print(column.name)
                    column = getattr(rw, columnlist.name)
                    toc = str(type(column))
                    #print("loading: {} to {} ".format(columnlist.name,toc))
                    if column is not None:
                        value=(column) #unicode
                        if toc == "<class 'bytes'>":
                            encoded_string = str(b64encode(column), 'utf-8')
                            value = encoded_string
                            if columnlist.name == "image":
                                fields.append(value)
                        if toc == "<type 'bool'>":
                            if column is False:
                                value="0"
                            else:
                                value="1"
                        if toc == "<type 'datetime.datetime'>":
                            #print("DATE TIME!!")
                            value = column.strftime("%Y-%m-%d")
                            #print(value)
                    else:
                        if toc == "<type 'str'>":
                            value = u""
                        if toc == "<type 'unicode'>":
                            value=u""
                        if toc == "<type 'datetime.datetime'>":
                            value=""
                        else:
                            value="0"
                            #print("loading: {} to {} type:{}".format(str(column), value, str(type(column))))

                    fields.append(value)
                records.append({self.indexkey:  str(getattr(rw, self.indexkey)), 'cell': fields})
                fields=[]
            #print(records)
        else:
            selectedpage = int(self.kw['page']) # 0; # get the requested page
            limit =  int(self.kw['rows']) # 50; #get how many rows we want to have into the grid
            sidx = self.kw['sidx'] #1; #get index row - i.e. user click to sort
            sord = self.kw['sord'] #"asc"; #// get the direction
            #print ("page:{} limit:{} sidx:{} sord:{}".format(selectedpage,limit,sidx,sord))
            operations={}
            operations['eq']="= '{}'"  # Equal
            operations['ne'] = "<> '{}'"  # Not Equal
            operations['lt'] = "< '{}'"  # Less Than
            operations['le'] = "<= '{}'"  # Less than or equal
            operations['gt'] = "> '{}'"  # Greater than
            operations['ge'] = ">= '{}'"  # Greater or equal
            operations['bw'] = "like '{}%'"  # Begins With
            operations['bn'] = "not like '{}%'"  # Does not begin with
            operations['in'] = "in ('{}')" # In
            operations['ni'] = "not in ('{}')"  # Not in
            operations['ew'] = "like '%{}'"  # Ends with
            operations['en'] = "not like '%{}'"  # Does not end with
            operations['cn'] = "like '%{}%'"  # Contains
            operations['nc'] = "not like '%{}%'"  # Does not contain
            operations['nu'] = "is null"  # is Null
            operations['nn'] = "is not null" # is not Null
            #value=MySQLdb.escape_string(self.kw['searchString'])
            #filters {"groupOp":"AND","rules":[{"field":"process","op":"eq","data":"Baja"},{"field":"installer","op":"eq","data":"Alberto"}]}
            if self.kw['filters'] != "":
                filter_json = json.loads(self.kw['filters'])
                i = 0
                for item in filter_json['rules']:
                    if i == 0:
                        i+=1
                        where = "WHERE {} {}".format(item['field'],operations['cn'].format(item['data']))
                    else:
                        where += "AND {} {}".format(item['field'], operations['cn'].format(item['data']))
            else:
                where="WHERE {} {}".format(self.kw['searchField'],operations[self.kw['searchOper']].format(self.kw['searchString']))

            if len(self.filter)>0:
                where = where + " and " + self.filter[0][0] + operations[self.filter[0][1]].format(self.filter[0][2])

            fields=self.model.__table__.columns
            myfields=""
            ndx=0
            pointer=0
            for item in fields:
                if item==self.indexkey:
                   ndx=pointer
                pointer=pointer+1
                myfields=myfields+item.name+","
            myfields=myfields[:-1]
            sql = "SELECT "+myfields+ " FROM "+self.model.__tablename__+" "+ where +" ORDER BY " + sidx + " "+ sord
            query = text(sql)
            result = engine.execute(query)
            data = result.fetchall()
            if limit<0:
                limit=0
            start=(limit*selectedpage)-limit
            if start < 0:
                start=0
            totalRecords=0
            records = []
            pos=0
            for row in data:
                fields=[]
                for item in row:
                    fields.append((item))#unicode
                key=str(fields[ndx])
                if pos>=start and pos<=start+limit-1:
                    records.append({self.indexkey: key, 'cell': fields})
                totalRecords=totalRecords+1
                pos=pos+1

            if totalRecords>0:
                totalPages=int(math.ceil(totalRecords / float(limit)))
            else:
                totalPages=0

            if selectedpage>totalPages:
                selectedpage=totalPages
        return dict(total=totalPages, page=selectedpage, records=totalRecords, rows=records)
</code></pre>
2. Agregar en el jqgrid el siguiente código debajo de los botónes del grid
<pre><code>
gridPLUTOexcel.jqGrid('filterToolbar',{stringResult: true,searchOnEnter : false});
</code></pre>
**NOTA** no olvidar cambiar gridPLUTOexcel por el ID de su jqgrid