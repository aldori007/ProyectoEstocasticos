# Proyecto Integrador de Procesos Estocásticos

**Dirigido al profesor Henry Carvajal Mora**  
**Asignatura:** Procesos Estocásticos, 2026-1  
**Universidad San Francisco de Quito (USFQ)**

Estimado profesor:

Este proyecto estudia dos decisiones financieras cotidianas mediante modelos
estocásticos sencillos: la decisión de comprar en línea por impulso y la
posibilidad de que una cuenta de ahorro llegue a convertirse en un depósito a
plazo fijo (DPF).

## ¿Qué analizamos?

### 1. Compra por impulso — `Random_Walks/`

Representamos los cambios en el impulso de compra como una caminata aleatoria.
El proceso puede terminar en compra, abandono del carrito o una sesión que
finaliza sin decisión. Comparamos distintos escenarios, incluida la presión
comercial y un *nudge* que invita a detenerse y reconsiderar la compra.

En el escenario base, el modelo estima que cerca del **29 %** de las sesiones
terminan en compra. Con el *nudge*, la probabilidad baja a cerca del **11 %**.

### 2. Ahorro y conversión a DPF — `Cadenas_Markov/`

Seguimos mes a mes una cuenta que puede estar activa, ahorrar ocasionalmente,
quedar dormida o enfrentar un choque de liquidez. El ciclo termina cuando la
cuenta se convierte en DPF o se cierra. También analizamos cómo se vería a largo
plazo la cartera de cuentas de un banco.

El modelo estima que el ahorro programado eleva la probabilidad de llegar a un
DPF de cerca del **23 % al 62 %**.

## Cómo comprobamos los resultados

Para cada aplicación comparamos cálculos matemáticos exactos con simulaciones
Monte Carlo. Usamos 50 000 trayectorias por escenario y una semilla fija para
que los experimentos puedan reproducirse. El código incluye comprobaciones
numéricas para detectar discrepancias.

## Organización del proyecto

- `Random_Walks/`: modelo, simulación y resultados de la compra en línea.
- `Cadenas_Markov/`: modelo, simulación y resultados de las cuentas de ahorro.
- `Paper_IEEE/`: informe técnico que reúne los dos análisis.
- `guia_presentacion.ipynb` e `index.html`: materiales de apoyo para la
  exposición. (el html bien chevere que vio es el index.html)

## Reproducir los análisis

Desde la carpeta principal del proyecto:

```bash
pip install numpy pandas matplotlib
python3 Random_Walks/src/main.py
python3 Cadenas_Markov/src/main.py
```

Los programas guardan sus figuras y tablas en las carpetas `results/` de cada
módulo. El informe se compila localmente con:

```bash
tectonic Paper_IEEE/main.tex
```

Atentamente,  
Dorian Alvarez
Xiao Li
Gabriel Cabrera
Issac Espinoza
