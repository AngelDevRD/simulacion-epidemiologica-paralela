# simulacion-epidemiologica-paralela

## Descripción
Simulación del modelo epidemiológico SIR (Susceptible-Infectado-Recuperado) implementada con programación paralela en Python. Compara el rendimiento entre ejecución secuencial y paralela usando múltiples núcleos del procesador, con visualización animada de resultados.

## Funcionalidades
- Implementación del modelo SIR para simulación de brotes epidémicos
- Ejecución paralela con 1, 2, 4 y 8 núcleos
- Comparación de tiempos y speedup entre versiones secuencial y paralela
- Visualización animada del brote (GIF)
- Generación de estadísticas y gráficas de curvas SIR
- Exportación de resultados en CSV

## Tecnologías utilizadas
- **Lenguaje:** Python 3
- **Librerías:** multiprocessing, numpy, matplotlib, pandas
- **Paradigma:** Programación paralela (taxonomía de Flynn)

## Cómo ejecutar el proyecto

### Requisitos previos
- Python 3.8+

### Instalación
```bash
pip install -r requirements.txt
```

### Ejecución
```bash
# Versión secuencial
python secuencial/Secuencial.py

# Versión paralela
python paralelo/Paralelo.py
```

## Estructura del proyecto
```
simulacion-epidemiologica-paralela/
├── secuencial/     # Implementación secuencial
├── paralelo/       # Implementación paralela (multiprocessing)
├── resultados/     # GIFs, gráficas PNG y estadísticas CSV
├── guardar.py      # Utilidades de guardado
└── requirements.txt
```

## Notas adicionales
- Los resultados muestran el speedup real obtenido con paralelización
- Limitación: el speedup real depende del hardware disponible
