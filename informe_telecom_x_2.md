# 📌 Informe – Telecom X (Parte 2): Predicción de Cancelación

**Fecha de generación:** 2025-08-14 12:19

## 1. Resumen
- **Observaciones totales:** 7267
- **Churn global:** 25.72%
- **Train size:** 5813 | **Churn train:** 25.72%
- **Test size:** 1454 | **Churn test:** 25.72%

## 2. Preparación de datos
- Variable objetivo: `churn` (binaria 0/1).
- Imputación: numéricas (mediana), categóricas (moda).
- Codificación: One-Hot Encoding (drop='first').
- Escalado: aplicado solo a modelos sensibles (LR, KNN).
- Balanceo: `class_weight='balanced'` en LR y RF.

## 3. Modelos y Métricas
| Modelo | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|
| LogisticRegression | 0.7448 | 0.5025 | 0.8102 | 0.6203 |
| RandomForest | 0.7840 | 0.6034 | 0.4679 | 0.5271 |
| KNN | 0.7627 | 0.5443 | 0.4759 | 0.5078 |

**Mejor modelo (por F1):** **LogisticRegression** → foco recomendado: **recall (detectar churners)**.

## 4. Matrices de Confusión
**LogisticRegression**

![LogisticRegression](reports/cm_logisticregression.png)

**RandomForest**

![RandomForest](reports/cm_randomforest.png)

**KNN**

![KNN](reports/cm_knn.png)


## 5. Variables más influyentes (Random Forest – Top 15)
| Variable | Importancia |
|---|---:|
| cargo_total | 0.1247 |
| meses_tenencia | 0.1228 |
| gasto_estimado | 0.1210 |
| cuentas_diarias | 0.1057 |
| cargo_mensual | 0.1050 |
| contrato_two year | 0.0514 |
| internet_servicio_fiber optic | 0.0470 |
| metodo_pago_electronic check | 0.0315 |
| servicios_contratados | 0.0292 |
| contrato_one year | 0.0224 |
| facturacion_electronica | 0.0213 |
| genero_male | 0.0203 |
| internet_seguridad | 0.0190 |
| internet_soporte | 0.0182 |
| customer.Partner_yes | 0.0166 |

## 6. Conclusiones
- El rendimiento más alto por F1 lo obtiene **LogisticRegression**.
- Ajustar umbral de decisión puede mejorar el equilibrio precisión/recall según el objetivo del negocio.
- Las variables económicas (p. ej., *cargo_total*, *cargo_mensual*, *gasto_estimado*) y de **contrato/tenencia** son determinantes en la cancelación.

## 7. Recomendaciones
1. Priorizar **recall (detectar churners)** en la operación (segmentación y campañas).
2. Incentivar **contratos de mayor duración** y paquetes con más servicios.
3. Revisar fricciones de **métodos de pago** asociados a mayor churn.
4. Monitoreo proactivo en **los primeros meses** (tenencia baja).
5. Probar **ajuste de umbral** y **SMOTE** si se busca más recall con clases desbalanceadas.

---

*Generado automáticamente por el pipeline de modelado (Parte 2).*