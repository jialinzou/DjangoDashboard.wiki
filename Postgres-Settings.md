Follow this [tutorial](http://www.postgresqltutorial.com/), you will install and run Postgres smoothly on your own machine. It shows an example of DVD rental store application, which is simple enough for any beginner to follow and covers most of basic concepts that you need in this project.  

Before integrate Postgres with your Django application. You need to install Postgres' python interface named 'psycopg2'.  
`pip install psycopg2`  
Try to import psycopg2 in python. If you get 'Library not loaded' error like this:  

    Library not loaded: @loader_path/../lib/libssl.dylib
    Referenced from: /usr/lib/libpq.5.dylib
    Reason: Incompatible library version: libpq.5.dylib requires version 1.0.0 or later, but libssl.0.9.8.dylib provides version 0.9.8
    Trace/BPT trap: 5  

It probably because some C library on your machine just need to be updated with current version of Postgres. Try following solution:  

    $ sudo rm /usr/lib/libssl.1.0.0.dylib  
    $ sudo rm /usr/lib/libcrypto.1.0.0.dylib   
    $ sudo rm /usr/lib/libpq.5.dylib  
    $ sudo ln -s   /Library/PostgreSQL/9.5/lib/libssl.1.0.0.dylib /usr/lib      
    $ sudo ln -s /Library/PostgreSQL/9.5/lib/libcrypto.1.0.0.dylib /usr/lib  
    $ sudo ln -s /Library/PostgreSQL/9.5/lib/libpq.5.dylib  /usr/lib    

Which remove old version of C libs and create a link to newer one.    
  