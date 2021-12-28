Basic
<pre>
handler = DBSession.query(Table).all()
handler = DBSession.query(Table).first()
</pre>

Filter By
<pre>
handler = DBSession.query(Table).filter_by(param=kw['param']).all()
</pre>

Like
<pre>
handler = DBSession.query(Table).filter(Table.param.like("%PARAM%")).all() # Like
handler = DBSession.query(Table).filter(Table.param.like("PARAM%")).all()  # Begin with
handler = DBSession.query(Table).filter(Table.param.like("%PARAM")).all()  # Finish with
</pre>

Order by
<pre>
handler = DBSession.query(Table).order_by(Table.param.asc()).all() # Acending
handler = DBSession.query(Table).order_by(Table.param.desc()).all() # Descending
</pre>

Diferent
<pre>
handler = DBSession.query(Table).filter(Table.param != 1).all()
</pre>

Multiple
<pre>
handler = DBSession.query(Table).filter_by(param=kw['param'],param2=kw['param2'],param=kw['param'])
handler = DBSession.query(Table).filter_by(param2=kw['param2'],param3=kw['param3']).filter(Table.param != 1).all()
handler = DBSession.query(Table).filter_by(param3=kw['param3']).filter(Table.param != 1,Table.param2 != kw['param2']).all()
</pre>