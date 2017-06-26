When I implemented all returning types using WebKit2 API on GTK, I did some manual tests. All returning types are okay, however when you execute do a long execution, the window go blank and it's not interactive. 

Example code:
`function calculatePrimes(iterations, multiplier) {`
 `var primes = [];`
 `for (var i = 0; i < iterations; i++) {`
   `var candidate = i * (multiplier * Math.random());`
   `var isPrime = true;`
   `for (var c = 2; c <= Math.sqrt(candidate); ++c) {`
     `if (candidate % c === 0) {`
         `// not prime`
         `isPrime = false;`
         `break;`
      `}`
   `}`
   `if (isPrime) {`
     `primes.push(candidate);`
   `}`
 `}`
 `return primes;`
`}`


`calculatePrimes(500, 1000000000);`

It takes a few minutes to run, and the result is great. However, the interface go blank in both implementations, async and sync.