La herencia es un mecanismo fundamental en la programación orientada a objetos que permite crear nuevas clases (subclases o clases hijas) a partir de clases existentes (superclases o clases padres). Las subclases heredan los atributos y métodos de sus superclases, lo que promueve la reutilización de código y la creación de jerarquías de clases.
## Tipos de Herencia
### Herencia Simple: Una subclase hereda de una única superclase.
### Herencia Múltiple: Una clase puede heredar de múltiples superclases. Esto permite combinar características de diferentes clases en una sola.
Precauciones: El orden de resolución de métodos (MRO) es crucial para evitar ambigüedades. Python utiliza el algoritmo C3 linealizado para determinar el orden.
Ejemplo:
class A:
    def x(self):
        print("A.x")

class B:
    def y(self):
        print("B.y")

class C(A, B):
    pass

c = C()
c.x()  # Imprime A.x
### Herencia Multinivel: Una subclase hereda de otra subclase.
### Herencia Híbrida: Combinación de múltiples tipos de herencia.
### Ejemplo
class Animal:
    def hacer_sonido(self):
        return "Sonido de animal"

class Perro(Animal):
    def hacer_sonido(self):
        return "Guau"
## Métodos Especiales:

### init(): Constructor de la clase.
### str(): Devuelve una representación en cadena del objeto.
### repr(): Devuelve una representación del objeto para depuración.
### eq(): Define la igualdad entre objetos.
### lt(), gt(), etc.: Definen operadores de comparación.

## Clases Abstractas y Métodos Abstractos:

### Clases abstractas: Se definen con la clase abc.ABC. No pueden ser instanciadas directamente.
### Métodos abstractos: Se declaran con el decorador @abstractmethod. Deben ser implementados en las subclases.
### Ejemplo
from abc import ABC, abstractmethod

class Figura(ABC):
    @abstractmethod
    def area(self):
        pass

class Rectangulo(Figura):
    def __init__(self, base, altura):
        self.base = base
        self.altura = altura

    def area(self):
        return self.base * self.altura
