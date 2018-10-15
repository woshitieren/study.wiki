# 1.程序
@app.route('/userlist')
def userlist():
	userlist = []
	with open('user.txt') as f:
		for l in f:
			userlist.append(l.split(':'))
		return render_template('userlist.html',usersxxx=userlist)
@app.route('/adduser')
def adduser():
	return render_template('adduser.html') 
@app.route('/confirmadd')
def confirmadd():
	user = request.args.get('user')
	pwd = request.args.get('pwd')
	with open('user.txt','a') as f:
		f.write(user+':'+pwd+'\n')
	return redirect('/userlist')
# 2.用户列表
#href超链接跳转
<a href="/adduser">add_user</a>
<table border="1">
{% for user in usersxxx %}
<tr>
	<td>{{user[0]}}</td>
	<td>{{user[1]}}</td>
</tr>
{% endfor %}
</table>
sssssssssssssssssss
s

ss
ssss

ss
sss
