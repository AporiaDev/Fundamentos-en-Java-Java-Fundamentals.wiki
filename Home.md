# Primera sesión en Java

## Primer "hola mundo" en Java

Para inicializarnos en el contexto de un lenguaje de programación, nunca esta de más empezar con nuestro primer **"Hola mundo"**, los lenguajes debido a su sintaxis en la mayoría de los casos tienen estructuras distintas, en el caso de Java nosotros inicializamos nuestro **hola mundo** de la siguiente forma: 

```Java
public class HolaMundo{
   public static void main (String args[]){
      System.out.println("Hola Mundo");
   }
}
```
De esta manera podemos hacer nuestro primer **"Hola mundo"** en Java, y vamos a poder imprimir mensajes en Java.

**Formas de imprimir un mensaje:**
*  **System.out.print():** Imprime sin salto de línea.
*  **System.out.println():** Imprime con salto de línea.
*  **System.out.printf():** Imprime con formato.
*  **System.out.format():** Similar a printf, imprime con formato.

**Secuencias de escape en java:**
*  **\t** inserta un espacio de tabulación en el texto.
*  **\n** Salto de linea.
*  **\r** Inserta lo siguiente.
*  **\\** Inserta (\).
*  **\"** Inserta (").

```Java
public class HolaMundo{
   public static void main (String args[]){

        System.out.println("Linea 1 \n Linea 2");
        System.out.println("Linea 1 \t Linea 2");
        System.out.println("Linea 1 \r Linea 2");
        System.out.println("Linea 1 \" Linea 2");
        System.out.println("Linea 1 \\ Linea 2");  
   }
}
```
Para facilitar la comprensión de lo que esta sucediendo se invita al lector a trabajar esta wiki en conjunto de Visual Studio Code, todo esto con finalidades practicas.

## Tipos de datos o varibles en Java
Los tipos de datos son las categorías por las cuales yo puedo identificar un elemento o variable con el cual será identificado en el sistema ejecutado en nuestra secuencia de programación. En java por excelencia hay dos tipos de datos; **los primitivos o simples y los que son por referencia**.

**Datos primitivos**

![image](https://github.com/user-attachments/assets/52f4c1af-5e01-47fd-bb06-0bda66f50052)
 
Los tipos de datos byte, short, int y long permiten trabajar con números enteros. Los tipos float y double, se usan para trabajar con valores con punto decimal. El tipo de dato boolean, se utiliza para trabajar con valores de verdad, los únicos valores de tipo boolean son false y true. El tipo de dato char es un carácter Unicode. Unicode es un estándar que define los caracteres necesarios para poder escribir la mayoría de los idiomas.

**Datos referencia**

![image](https://github.com/user-attachments/assets/a4a628dd-6484-4a2e-9a71-9d6498e638d6)

## ¿Cómo hacer una concatenación de texto?
Una concatenación en java con Strings se hace de la siguiente forma:
```Java
public class Concatenacion{
   public static void main(String args []){
      int num = 1;
      System.out.print("El numero es: " + num);
   }
}
```
Hay que tener en cuenta que puntualmente se deben hacer entre strings, por ejemplo, si tengo un dato booleano debe tener un cambio a String para poder ser concatenado un booleano se pasa a string de con el siguiente comando **Bolean.toString(Valor que se desea cambiar)**.

## Operadores aritméticos

Los operadores aritméticos en Java son muy similares a los de la mayoría de lenguajes de programación, para aclarar de una mejor forma los operadores en Java son los siguientes:
*  Suma +
*  Resta -
*  Multiplicación *
*  División / 
*  Residuo o modulo %
 



