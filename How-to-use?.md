#### How to use it ?

It is very easy to work with this tiny library.

First you need to call the ajaxy method .

Then use the output method and the rest depends on you.

###### Example : 

```javascript
var result = document.querySelector("#result");
var url ="src/info.json"
var ajax = new Ajaxy("get",url,"text")

ajax.output = function(resp){
 var datas = JSON.parse(resp)
for(let data of datas.cars){
result.innerHTML += " Brand : "+data.brand+"<br>" +" Year : "+data.year+ "<br>"+" Speed : "+data.speed +"<br><br>"

}



}

```
#### the parameter text is the responseType (responseType is the type of the file you are fetching)

#### get is the method
 it could be 
#### post 
depending on what you want to achieve.

You can see the entire example in the example folder within the repository.