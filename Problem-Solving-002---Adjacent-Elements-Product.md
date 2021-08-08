# Adjacent Elements Product

This is an exercise from CodeSignal Website.

Given an array of integers, find the pair of adjacent elements that has the largest product and return that product.

__Example__

For inputArray = [3, 6, -2, -5, 7, 3], the output should be
adjacentElementsProduct(inputArray) = 21.

7 and 3 produce the largest product.

## Using a loop

The more intuitive solution could be assigning the product of the first 2 array elements as the temporary answer. Loop for each next array element, take the product of this 2 adjacent numbers, if it is bigger assign this as the answer, otherwise maintain the previous.

```javascript
function adjacentElementsProduct(inputArray) {
    var product = inputArray[0] * inputArray[1];
    for (var i = 1; i < inputArray.length - 1; i++) {
        var next_product = inputArray[i] * inputArray[i + 1];
        if (next_product > product) {
            product = next_product;
        }
    }
    return product;
}
```

Instead of using the __if__, it's possible to use the __Math.max()__ method to compare the numbers. This way the code is more readable:

```javascript
function adjacentElementsProduct(inputArray) {
    let product = inputArray[0] * inputArray[1];
    for (let i = 1; i < inputArray.length - 1; i++) {
        let next_product = inputArray[i] * inputArray[i + 1];
        product = Math.max(product, next_product);
    }
    return product;
}
```
Here the method __Math.max()__ just returns the bigger of  a list, in this case with only 2 terms, repeating this operation for each loop iteration. 

As a best practices we also used the __let__ method to localy initialize the variables, instead of the global __var__ initialization. It isolates the variables inside the function, avoiding possible modification of homonimous global variables.

## Using reduce

The __reduce__ method applies a "callback" function to each element in the array.

```javascript
function adjacentElementsProduct(inputArray) {
    inputArray.reduce( (product, input, i) => {
        return Math.max(product, input * inputArray[i + 1]);
    });
}
```
We used the idiom __()=>{}__ instead of __function(){}__.

We didn't need to initialize the variables as they are parameters for the callback function. Note that the __reduce__ method is not a loop. 

The parameters of reduce method are: 

__product:__ The initialValue, or the previously returned value of the function.

__input:__ The value of the current element.

__i:__ The current array index.

## Using a map

Other solution could be taking all possible multiplication in an array map, choosing the bigger, using a map.

```javascript
function adjacentElementsProduct(arr) {
    return Math.max(...arr.slice(1).map((x,i)=>[x*arr[i]]))
}
```
This code may appear intriguing or obscure, so we have to separate it in parts to understand what happens here:

Here the method __Math.max()__ returns the bigger element of a list.

The array is referedi to a list, using the idiom __(...array)__, named __spread__ operator.

The method __slice(1)__ returns the array without the first element.

The __map__ method returns the array with a callback function applied to each element. The parameters are the current element __x__ and the current index __i__. 

Note that this index __i__ applied to the array __arr__ will return the value of the very before element, so this expression multiplies the current element by the previos element in the array, assigning the result to a new unnamed array from where is selected the bigger value.

