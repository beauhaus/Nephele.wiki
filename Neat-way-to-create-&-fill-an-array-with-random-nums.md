[Perf Benchmark](http://jsben.ch/HHo3Q)

## ES6
`Array.from({ length: 1700 }, () => Math.random());`
## ES5 (one single call to Math.random())
`const arrMaker=(length) => {
  const tilesArray = [];
  var r = Math.random();
  for(let i=0;i<length;i++){
    tilesArray[i]=r;
    r=r/3;
    r=r*1000;
    r=r-Math.floor(r);
  }
  return tilesArray;
}`

