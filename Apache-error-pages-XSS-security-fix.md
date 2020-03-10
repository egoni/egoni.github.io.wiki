Vulnerable code in `HTTP_GONE.html.var` and `HTTP_NOT_FOUND.html.var` file:
```Apache
<a href="<!--#echo encoding="url" var="HTTP_REFERER" -->">
```
Replace `HTTP_REFERER` with `#`
```Bash
sed -i 's/<!--#echo encoding="url" var="HTTP_REFERER" -->/#/g' HTTP_GONE.html.var
sed -i 's/<!--#echo encoding="url" var="HTTP_REFERER" -->/#/g' HTTP_NOT_FOUND.html.var
```