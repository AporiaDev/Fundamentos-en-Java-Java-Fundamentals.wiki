# Arreglos o vectores

Los arreglos o vectores sirven para guardar datos de forma temporal, los datos guardados en un vector tienen que ser de el mismo tipo. El primer valor o dato toma el índice 0, los índices no inician en 1 si no en 0.

**Inicialización por defecto de los arreglos**
* int[ ]
* double[ ]
* char[ ]
* boolean[ ]
* String[ ]

## Dos formas de crear arreglos

Hay varias formas de crear un arreglo en Java pero en este caso, solo se mostraran dos formas de hacer arreglos en Java las cuales son las siguientes:

**Primera:** Para esta forma lo primero será crear un objeto String, luego asignaremos los valores a dicho arreglo para que sea más claro se enseñare la estructura en Java.

```Java

public class Arreglo{
   piblic static void main (String args[]){
       String[] nombres = new String[5];
       nombres[0] = "Bryan";
       nombres[1] = "Brenda";
       nombres[2] = "Andrey";
       nombres[3] = "Aleysia";
       nombres[4] = "Silva";
   }
}

```

**Segunda:**La segunda se hace indicando, desde que se crea el objeto los valores que contiene el arreglo

```Java

public class Arreglo{
   piblic static void main (String args[]){
       String[] nombres = {"Bryan","Andrey"};
   }
}

```

Para imprimir los valores de un arreglo en Java lo hacemos de la siguiente forma:

```Java

public class Arreglo{
   piblic static void main (String args[]){
       String[] nombres = new String[5];
       nombres[0] = "Bryan";
       nombres[1] = "Brenda"
       nombres[2] = "Andrey"
       nombres[3] = "Aleysia"
       nombres[4] = "Silva"
//Primera forma
      for (int i = 0; i < nombres.lenght; i++){
           System.out.print(nombres);
      }
//Segunda forma
      for (String nombre : nombres){
         System.out.print(nombre + "\n");
      }
   }
}

```