# Resultados de testing — P1 (Aparcamiento)

Repositorio: https://github.com/Alvaroogrcc/ISO2-2026-B2.01-Testing-P1

Resultados obtenidos con `mvn -B verify` el 2026-12-15 (JDK 27, Maven 3.10.1). Fuentes: `target/surefire-reports/TEST-*.xml` y `target/site/jacoco/jacoco.csv`.

## Informe Surefire

| Suite de pruebas | Tests | Fallos | Errores | Omitidos | Tiempo (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| `aparcamiento.AparcamientoAppTest` | 3 | 0 | 0 | 0 | 0,173 |
| `aparcamiento.CalcularCosteBordesTest` | 8 | 0 | 0 | 0 | 0,206 |
| `aparcamiento.CalcularCosteDecisionesTest` | 10 | 0 | 0 | 0 | 0,052 |
| `aparcamiento.CalcularCosteEachUseTest` | 24 | 0 | 0 | 0 | 0,059 |
| `aparcamiento.CalcularCosteMCDCTest` | 10 | 0 | 0 | 0 | 0,025 |
| `aparcamiento.CalcularCostePairwiseTest` | 28 | 0 | 0 | 0 | 0,051 |
| **Total** | **83** | **0** | **0** | **0** | **0,566** |

## Informe JaCoCo

| Ámbito | Instrucciones | Ramas | Líneas | Métodos |
| --- | ---: | ---: | ---: | ---: |
| **Global** | **100,00 % (175/175)** | **100,00 % (14/14)** | **100,00 % (48/48)** | **100,00 % (8/8)** |
| `aparcamiento.Consola` | 100,00 % (35/35) | — (0/0) | 100,00 % (11/11) | 100,00 % (4/4) |
| `aparcamiento.AparcamientoApp` | 100,00 % (136/136) | 100,00 % (14/14) | 100,00 % (35/35) | 100,00 % (3/3) |
| `aparcamiento.EstanciaInvalidaException` | 100,00 % (4/4) | — (0/0) | 100,00 % (2/2) | 100,00 % (1/1) |

`mvn -B verify` finalizó correctamente con los umbrales configurados de cobertura (líneas y ramas ≥ 80 %).
