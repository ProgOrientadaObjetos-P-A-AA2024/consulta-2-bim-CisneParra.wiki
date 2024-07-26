El polimorfismo es la capacidad de que objetos de diferentes clases puedan ser tratados como si fueran de la misma clase. Esto se logra gracias a la herencia y a la redefinición de métodos en las subclases.
# Tipos de Polimorfismo en Python
## Polimorfismo de parámetros: Un mismo método puede aceptar argumentos de diferentes tipos.
## Polimorfismo de retorno: Un mismo método puede devolver diferentes tipos de datos.
## Sobrecarga de métodos: Una clase puede tener múltiples métodos con el mismo nombre pero diferentes parámetros.
## Anulación de métodos: Una subclase puede redefinir un método heredado de la superclase.
### Ejemplo
class Gato(Animal):
    def hacer_sonido(self):
        return "Miau"

def imprimir_sonido(animal):
    print(animal.hacer_sonido())

# Uso
perro = Perro()
gato = Gato()

imprimir_sonido(perro)  # Salida: Guau
imprimir_sonido(gato)   # Salida: Miau
