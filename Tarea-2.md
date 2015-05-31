                                     # CLASES DE WRAPPER EN JAVA

### También son conocidos como clases envoltorio y son muy convenientes por poder tratar los datos primitivos (int, boolean, etc.) como objetos. Por ejemplo, los contenedores definidos por el API en el package java.util (Arrays dinámicos, listas enlazadas, colecciones, conjuntos, etc.) utilizan como unidad de almacenamiento la clase Object. Dado que Object es la raíz de toda la jerarquía de objetos en Java, estos contenedores pueden almacenar cualquier tipo de objetos. Pero los datos primitivos no son objetos, con lo que quedan en principio excluidos de estas posibilidades.
Un ejemplo de esto seria:

public class Entero {
    private int valor;
    
    Entero(int valor) {
        this.valor = valor;
    } 

    int intValue() {
        return valor;
    }
}

Las clases envoltorio existentes son:

* Byte para byte.
* Short para short.
* Integer para int.
* Long para long.
* Boolean para boolean
* Float para float.
* Double para double. 
* Character para char.

Las clases envoltura se usan como cualquier otra:

Integer i = new Integer(5);
int x = i.intValue();

Hay que tener en cuenta que las operaciones aritméticas habituales (suma, resta, multiplicación) están definidas solo para los datos primitivos por lo que las clases envoltura no sirven para este fin.