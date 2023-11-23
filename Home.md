# Consulta sobre Scala 

### Nombre: Richard Ortiz

1. Crear una función con nombre (integracion) que use el método de Simpson para
calcular el valor aproximado de cualquier función .

```scala

//Primero se crea una funcion llamada integracion que recibe 3 parametros
def integracion(f:Double => Double,a:Double,b:Double): Double = {

  val x:Double = (a + b) / 2

  (b - a) * (f(a) + 4 * f(x) + f(b) ) / 6

}

//Ejercicios

val f1 =(x:Double) => -Math.pow(x,2) + (8 * x) - 12

integracion(f1,3,5) 

val f2 = (x:Double) => 3 * Math.pow(x,2)

integracion(f2,0,2)

val f3 = (x:Double) => (x + 2 * Math.pow(x,2) - Math.pow(x,3) + 5 * Math.pow(x,4))

integracion(f3,-1,1)

val f4 = (x:Double) => (2 * x + 1) / (Math.pow(x,2) + x)

integracion(f4,1,2)

val f5 = (x:Double) => (math.exp(x))

integracion(f5,0,1)

val f6 =(x:Double) => (1) / math.sqrt(x - 1)

integracion(f6,2,3)

val f7 = (x:Double) => 1 / (1 + math.pow(x,2))

integracion(f7,0,1)

//Resultados:

val f1: Double => Double = <function>
val res0: Double = 7.333333333333333

val f2: Double => Double = <function>
val res1: Double = 8.0

val f3: Double => Double = <function>
val res2: Double = 4.666666666666667

val f4: Double => Double = <function>
val res3: Double = 1.0999999999999999

val f5: Double => Double = <function>
val res4: Double = 1.7188611518765928

val f6: Double => Double = <function>
val res5: Double = 0.8288488508162422

val f7: Double => Double = <function>
val res6: Double = 0.7833333333333333

//funcion error que recibe 2 parametros y usa una funcion abs para calcular el valor absoluto

def error( valorEsperado:Double,valorObtenido:Double): Double ={

  math.abs(valorEsperado - valorObtenido)

}

//calculo de valor absoluto

error(valorEsperado = 7.33,res0)

error(valorEsperado = 8,res1)

error(valorEsperado =  3.333,res2)

error(valorEsperado = 1.09861,res3)

error(valorEsperado = 1.71828,res4)

error(valorEsperado = 0.828427,res5)

error(valorEsperado = 0.785398,res6)

//resultado:

val res7: Double = 0.0033333333333329662
val res8: Double = 0.0
val res9: Double = 1.3336666666666668
val res10: Double = 0.0013899999999997803
val res11: Double = 5.811518765928003E-4
val res12: Double = 4.2185081624213083E-4
val res13: Double = 0.0020646666666667146
```