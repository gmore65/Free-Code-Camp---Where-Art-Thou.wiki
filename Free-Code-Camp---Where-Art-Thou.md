Welcome to the Free-Code-Camp---Where-Art-Thou wiki!


# **Javascript**



function whereAreYou(collection, source) {
  // What's in a name?
  var arr = [];
  // Only change code below this line
  var keyLength = Object.keys(collection).length;
  var keyValueLength = source.length;
  var keyValue = Object.keys(source);
  var matchValue = false;
  //console.log(keyValue)
  


  for (var x = 0; x < keyLength; x++) {
    for (var sourceValue in source) {
     console.log(collection[0][sourceValue]);
    
      //console.log(source[sourceValue]);
      //console.log(collection[x].hasOwnProperty(sourceValue));
      if (collection[x].hasOwnProperty(sourceValue) === true &&
          collection[x][sourceValue] == source[sourceValue]) {

            matchValue = true;
            console.log("test1");
          } else {
            matchValue = false;
            console.log("test");
          }
        
        }
				if (matchValue === true) {
          arr.push(collection[x]);
      }
    }
    console.log(arr);
    // Only change code above this line
    //return arr;
  }

whereAreYou([{ first: "Romeo", last: "Montague" }, { first: "Mercutio", last: null }, { first: "Tybalt", last: "Capulet" }], { last: "Capulet" })
