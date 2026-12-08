# Complejidad de la Atención en Transformers: O(n²) vs. Atención Lineal

*Estudiante:* Lizeth Aguilera  
*Tema:* Modelos de lenguaje (LLM) e IA generativa — Complejidad de la atención en Transformers  

## Descripción del Proyecto
Este repositorio contiene la implementación desde cero en Python (utilizando únicamente operaciones matriciales básicas con NumPy) de dos mecanismos de autoatención:
1. *Atención Estándar (Scaled Dot-Product Attention):* Complejidad temporal y espacial cuadrática O(n²).
2. *Atención Lineal (Linear Attention):* Alternativa optimizada mediante funciones kernel y propiedad asociativa con complejidad O(n).

## Archivos del Repositorio
* atencion_transformers.py: Implementación desde cero de ambos algoritmos, pruebas unitarias y medición experimental de tiempo y memoria.
* comparativa_atencion.png: Gráficas comparativas de tiempo de ejecución y consumo de memoria frente a las curvas teóricas.

## Instrucciones de Ejecución
1. Instalar las dependencias necesarias:
   bash
   pip install numpy matplotlib
   
2. Ejecutar el programa:
   bash
   python atencion_transformers.py
