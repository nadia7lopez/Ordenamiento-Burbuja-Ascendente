# Ordenamiento-Burbuja-Ascendente
#Ordenamiento Burbuja Ascendente mediante arreglos
def burbuja_ascendente(lista):
    
    "Ordena una lista de números de forma ascendente usando el método burbuja."
    n = len(lista)
    for i in range(n - 1):
        for j in range(n - 1 - i):
            if lista[j] > lista[j + 1]:
                lista[j], lista[j + 1] = lista[j + 1], lista[j]
    return lista


if __name__ == "__main__":
    cantidad = int(input("Ingresa la cantidad de elementos: "))
    numeros = []

    for i in range(cantidad):
        num = int(input(f"Ingresa el número {i + 1}: "))
        numeros.append(num)

    lista_ordenada = burbuja_ascendente(numeros)
    print("Lista ordenada de forma ascendente:", lista_ordenada)
