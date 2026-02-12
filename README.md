using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        int cantidad = 0;

        // Solicitar cantidad de personas (validación)
        while (true)
        {
            Console.Write("Ingrese la cantidad de personas a registrar: ");
            string inputCantidad = Console.ReadLine();

            if (int.TryParse(inputCantidad, out cantidad) && cantidad >= 1)
            {
                break;
            }
            else
            {
                Console.WriteLine(" Entrada no válida. Debe ingresar un número mayor o igual a 1.\n");
            }
        }

        List<string> nombres = new List<string>();
        List<int> edades = new List<int>();

        // Solicitar datos de cada persona
        for (int i = 0; i < cantidad; i++)
        {
            Console.WriteLine($"\nPersona #{i + 1}");

            Console.Write("Nombre: ");
            string nombre = Console.ReadLine();
            nombres.Add(nombre);

            int edad;
            while (true)
            {
                Console.Write("Edad: ");
                string inputEdad = Console.ReadLine();

                if (int.TryParse(inputEdad, out edad) && edad >= 0)
                {
                    break;
                }
                else
                {
                    Console.WriteLine(" Edad no válida. Ingrese un número correcto.");
                }
            }

            edades.Add(edad);
        }

        // Caso especial: una sola persona
        if (cantidad == 1)
        {
            Console.WriteLine("\n--- Resultado ---");
            Console.WriteLine($"Nombre: {nombres[0]}");
            if (edades[0] >= 18)
                Console.WriteLine("Es mayor de edad.");
            else
                Console.WriteLine("Es menor de edad.");
        }
        else
        {
            Console.WriteLine("\n--- Lista General ---");
            for (int i = 0; i < nombres.Count; i++)
            {
                Console.WriteLine($"{nombres[i]} - {edades[i]} años");
            }

            List<string> mayores = new List<string>();
            List<string> menores = new List<string>();

            for (int i = 0; i < nombres.Count; i++)
            {
                if (edades[i] >= 18)
                    mayores.Add($"{nombres[i]} - {edades[i]} años");
                else
                    menores.Add($"{nombres[i]} - {edades[i]} años");
            }

            if (mayores.Count > 0)
            {
                Console.WriteLine("\n--- Mayores de Edad ---");
                foreach (var persona in mayores)
                {
                    Console.WriteLine(persona);
                }
            }

            if (menores.Count > 0)
            {
                Console.WriteLine("\n--- Menores de Edad ---");
                foreach (var persona in menores)
                {
                    Console.WriteLine(persona);
                }
            }
        }

        Console.WriteLine("\nPrograma finalizado. Presione una tecla para salir.");
        Console.ReadKey();
    }
}
