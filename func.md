
Al cargar recv_internal la pila tendrá una celula en formato exótico que se convierte a usabel con CTOS.

Al convertirse es una cadena de bits que comienza con 0043

Un mensaje por enviar se puede armar así:

```func
  slice ad = my_address();                                                                                                                  
  var message = begin_cell()                                                   
    .store_uint(0, 90)                                                         
    .store_uint(0x19, 6)                                                       
    .store_slice(ad)                                                           
    .store_grams(0xff)                                                         
    .store_uint(0, 1 + 4 + 4 + 64 + 32 + 1 + 1)                                
    .store_uint(0xffffffff, 32) ;; message_body                                
  .end_cell();        
```

O uno más simple:

```func
    slice ad = my_address();                                                                                                                  
    var message = begin_cell()                                                   
      .store_uint(0x9,4) ;; 4                                                    
      .store_slice(ad) ;; 4+267= 271  0043800efd...73010                         
    .end_cell();   
```
