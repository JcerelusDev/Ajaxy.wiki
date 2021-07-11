#### How to use it ?

It is very easy to work with this tiny library.

First you need to call the ajaxy method .

Then use the output function and the rest depends on you.

###### Example : 

```javascript
var result = document.querySelector("#result");
var url ="src/info.json"
var ajax = new Ajaxy(url,"text")

ajax.output = function(resp){
 datas = JSON.parse(resp)
for(data of datas.cars){
result.innerHTML += " Brand : "+data.brand+"<br>" +" Year : "+data.year+ "<br>"+" Speed : "+data.speed +"<br><br>"

}



}

```
#### the parameter text is the responseType (responseType is the type of the file you are fetching)

You can see the entire example in the example folder within the repository.