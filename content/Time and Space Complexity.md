---
date: 2026-01-23
last modified: 2026-01-23
tags:
  - dsa
---
## Types of Function

| Function | Class       |
| -------- | ----------- |
| O(1)     | Constant    |
| O(log n) | Logarithmic |
| O(n)     | Linear      |
| O(n^2)   | Quadratic   |
| O(n^3)   | Cubic       |
| O(2^n)   | Exponential |
> 1 < log n < sqrt(n) < n < n log n < n^2 < n^3 < 2^n < n^n 
## Asymptotic Notations



## Examples

### O(n)

```
for(int i=0;i<n;i++) {
	stmt;
}

for(int i=n;i>0;i--) {
	stmt; 
}

for(int i=0;i<n;i+=2) {
	stmt;  
}
```
### O(n^2)

```
for(int i=0;i<n;i++) {
	for(int j=0;j<n;j++) {
		stmt; 
	}
}

for(int i=0;i<n;i++) {
	for(int j=0;j<i;j++) {
		stmt;
	}
}
```
### O(sqrt(n))

```
p=0;
for(int i=0;i<n;i++) {
	p = p+i;
}

for(int i=0;i*i<n;i++) {
	stmt;
}

i=1;k=1;

while(k < n) {
	k=k+i;
	i++;
	stmt;
}
```
### O(log n)

> We should take ceil values.

```
for(int i=0;i<n;i*=2) {
	stmt;
}

for(int i=n;i>=1;i/=2) {
	stmt;
}
```

### O(n log n)

```
for(int i=o;i<n;i++){
	for(int j=1;j<n;j*=2){
		stmt;
	}
}
```
### O(log log n)

```
p=0;
for(int i=1;i<n;i*=2) {
	p++;
}

for(int j=1;j<p;j*=2) {
	stmt;
}
```

