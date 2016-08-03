# Welcome to my xcss wiki!

XCSS is a simple framework for building WebApps.
By adding more power to  css rules routing and styling become easier.

The XCSS parses css files in the origin domain and adds functionality
like extending and applying styles events and routes.  

You can for example write:

    .RedBox {
       background-color:red;
       border:1px solid black 
    }

    .RedHelloBox EXTENDS .RedBox {
      content:'Hello world';
    }


