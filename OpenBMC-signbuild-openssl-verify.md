* Gen private key  
  `openssl genrsa -out private.key 2048`  
* Get public key  
  `openssl pkey -in private.key -pubout -out publickey`  

* Using private.key to sign image-kernel and get image-kernel.sig  
  `openssl dgst -sha256 -sign private.key -out image-kernel.sig image-kernel`

* Verify 
  ```
  $ openssl dgst -sha256 -verify publickey -signature image-kernel.sig image-kernel
  Verified OK
  ```