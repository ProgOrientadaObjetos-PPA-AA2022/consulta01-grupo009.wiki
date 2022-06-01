Python es un lenguaje orientado a objetos, de modo que tiene soporte de primer nivel para la creación de clases. Para crear una clase vamos a emplear la palabra “class” seguido de un nombre escrito en minúscula, a excepción de la primera letra de cada palabra que se escribe en mayúscula y omitiendo el uso de guiones bajos.
Ejemplo: 
   
class Alumno:
    pass

La palabra “pass” sirve para rellenar un espacio que es requerido sintácticamente, no tiene ninguna función además de rellenar ese espacio, por lo que tenemos una clase vacía llamada “Alumno”.

Para agregar métodos dentro de una clase es necesario utilizar la nomenclatura de antes con la excepción de que en vez de “pass” se escribe “def”, todos los métodos definidos dentro de una clase deberán tener al menos un argumento, por convención se lo llama “self”, esto es una referencia a la instancia de la clase. 
 
class Alumno:
    def saludar(self):
        print("Hola, mundo!")

Una clase también puede contener variables, a las que se conoce con el nombre de atributos. Para crear atributos se define un método especial llamado “__init__()” y este es invocado automáticamente por Python siempre que se crea un constructor.
 
class Alumno:

    def __init__(self):
        self.nombre = "Kevin"

    def saludar(self):
        print(f"Hola, {self.nombre}!")

Como se puede observar, en el constructor se crea una variable, ejemplo “nombre”, y para que esta no desaparezca después de finalizar la función y se pueda acceder desde otros métodos de la clase se la define 

