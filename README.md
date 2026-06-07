# TareaFinalSimulacion
Simulacion de parqueaderos - Centro Comercial Supercentro
Descripcion del proyecto
Este proyecto simula el sistema de pago de parqueaderos del centro comercial Supercentro utilizando colas M/M/1 independientes. El objetivo es determinar si 3 cajeros son suficientes para atender la demanda o si se necesita instalar un cuarto cajero.

Tipos de usuarios
Tipo	Probabilidad	Tiempo servicio	Tiempo llegada
Rapido	25%	1 min	3 min
Normal	20%	3 min	3 min
Lento	30%	4 min	5 min
Muy lento	25%	6 min	7 min
Parametros de simulacion
Tiempo de simulacion: 50,000 minutos por replica

Numero de replicas: 100 por escenario

Estado transitorio eliminado: 5,000 minutos

Semilla fija: 42 (resultados reproducibles)

Resultados principales
Indicador	Valor
Cajero mas rapido	Cajero 3 (3.55 min)
Cajero mas lento	Cajero 2 (3.56 min)
Tiempo de espera con 3 cajeros	15.01 min
Tiempo de espera con 4 cajeros	14.99 min
Mejora al agregar un cajero	0.18%
Conclusion
La mejora es menor al 1%. No se recomienda instalar un cuarto cajero. La prioridad debe ser optimizar la velocidad de atencion de los usuarios lentos.

Como ejecutar el codigo
Instalar dependencias:
pip install -r requirements.txt

Ejecutar el codigo:
python codigo.py

Al iniciar, seleccionar si se desea usar semilla fija (s/n)

Archivos generados
El codigo genera 5 graficas:

convergencia.png

antes_despues.png

histograma.png

comparacion.png

verificacion_calibracion.png

Autor
[Tu nombre]

Fecha
Junio 2026

