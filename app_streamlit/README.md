# Clasificador de platos peruanos (Streamlit)

App del Proyecto PC3: sube una foto y muestra el plato predicho y las probabilidades de las 5 clases.
Usa el modelo guardado en `modelo_final/` (no reentrena nada).

## Estructura
```
app.py                  interfaz
clasificador.py         carga del modelo y preprocesamiento
requirements.txt        librerias
.streamlit/config.toml  tema
modelo_final/           <- copiar aqui lo que genero la Fase V
```

## Ejecutar en local
```
pip install -r requirements.txt
streamlit run app.py
```
