# 🚀 Pydantic Learning Labs

[![Pydantic](https://img.shields.io/badge/Pydantic-2.0+-green.svg)](https://pydantic-docs.helpmanual.io/)
[![Python](https://img.shields.io/badge/Python-3.8+-yellow.svg)](https://www.python.org/)
[![Prefect](https://img.shields.io/badge/Prefect-2.0+-blue.svg)](https://www.prefect.io/)
[![Polars](https://img.shields.io/badge/Polars-Fast__DataFrames-red.svg)](https://pola.rs/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Una colección de ejercicios prácticos que documentan mi dominio de **Pydantic** para validación de datos, desde esquemas básicos hasta patrones avanzados de integración con sistemas de data engineering.


## 📚 Mi Progreso con Validación de Datos

Este repositorio muestra mi evolución en el uso de **Pydantic** para garantizar la calidad e integridad de los datos, desde validaciones simples hasta esquemas complejos integrados con pipelines de data engineering.

---

## 🏗️ Estructura del Repositorio

### 🔰 **01 - Validación Básica**

| Carpeta                | Tecnologías    | Conceptos Aprendidos                           |
|------------------------|----------------|------------------------------------------------|
| **`01-basic-validation`** | Pydantic, TOML | Modelos básicos, field constraints, type hints |

### ⚡ **02 - Patrones Avanzados**

| Carpeta                    | Tecnologías               | Conceptos Aprendidos                             |
|----------------------------|---------------------------|--------------------------------------------------|
| **`multiple-models`**      | Pydantic, Polars, Prefect | Validación multi-modelo, configuración compleja  |
| **`integration-patterns`** | Pydantic, Prefect, Polars | Integración con workflows, validación de schemas |

## 🎯 Habilidades y Patrones Dominados

### 🐍 **Validación con Pydantic**

```python
# Modelos con constraints avanzados
class ConfigJoin(BaseModel): 
    archivos: List[str] = Field(..., min_length=2)
    output_file: str
    on: str
    how: Literal['inner', 'left', 'outer']

# Validación multi-modelo
validador = {k: v(**read[k]) for k, v in Models_Map.items() if k in read}
```

### 🔄 **Integración con Data Engineering**

```python
# Validación de esquemas de DataFrames
schema_df_1, schema_df_2 = df_1.collect_schema(), df_2.collect_schema()
if self.config.on not in schema_df_1 or self.config.on not in schema_df_2: 
    logger.error(f'La columna {self.config.on} no se encuentra en los DataFrames')
    raise ValueError(f'La columna {self.config.on} no se encuentra en los DataFrames')
```

### ⚙️ **Configuración Robusta**

```python
# Settings management con validación
class Config(BaseModel): 
    file_csv: str
    output_file: str
    streaming: Literal['default', 'streaming']

class RollingColumns(BaseModel):
    rolling_columns: List[str] = Field(..., min_length=1)
    window_size: int = Field(..., gt=0)
    window_shift: int
```

## 🚀 Ejemplos de Implementación

### 🔰 **Concepto Básico: Model Definition**

```python
class Models(BaseModel): 
    lr: float 
    hidden_layers: List[int] = Field(..., min_length=1)

# Uso: Validación automática de tipos y constraints
config = Models(**toml_data['models'])
```

### ⚡ **Patrón Avanzado: Multiple Models**

```python
# Mapeo dinámico de modelos para configuraciones complejas
Models_Map = {
    'Config' : Config, 
    'Rolling_Columns' : RollingColumns
}

# Validación unificada de múltiples secciones
validador = {k: v(**read[k]) for k, v in Models_Map.items() if k in read}
```

### 🔄 **Integración: Data Pipeline Validation**

```python
class ConfigJoin(BaseModel): 
    archivos: List[str] = Field(..., min_length=2)  # Mínimo 2 archivos
    output_file: str
    on: str
    how: Literal['inner', 'left', 'outer']  # Solo joins válidos

# Integración con Prefect workflow
@flow(name='Pipeline Join')
def pipeline(self): 
    data = self.obtencion()
    df = self.join_dfs(lista=data)
    self.guardar(df=df)
```

## 📦 Instalación y Uso

### **Requisitos**

```bash
# requirements.txt
pydantic>=2.0.0
prefect>=2.0.0
polars>=0.19.0
tomli>=2.0.0
```

### **Ejecutar un Ejercicio** 

```bash
# Clonar el repositorio
git clone https://github.com/sm7ss/pydantic-learning-labs.git
cd pydantic-learning-labs

# Instalar dependencias
pip install -r requirements.txt

# Ejecutar validación básica
cd 01-basic-validation/model-definition
python -c "
from PydanticVal import ReadTOML
validator = ReadTOML('config.toml')
result = validator.read_toml()
print('Configuración validada:', result)
"
```

### 🛠 **Tecnologías Integradas**

| Tecnología   | Versión | Propósito                     |
|--------------|---------|-------------------------------|
| **Pydantic** | 2.0+	 | Validación de datos y modelos |
| **Prefect**  | 2.0+	 | Orchestration de workflows    |
| **Polars**   | 0.19+	 | Procesamiento de datos        | 
| **Python**   | 3.8+	 | Lenguaje base con type hints  |
| **TOML**     | -       | Configuración legible         |

## 🔍 Patrones de Validación Implementados

### **1. Type Safety Estricta**

- Validación de tipos nativa de Python
- Literal types para valores específicos
- Listas con constraints de longitud

### **2. Configuración Robusta**

- Multi-model validation para configuraciones complejas
- Field constraints (min_length, gt, etc.)
- Validación de archivos y paths

### **3. Integración con Data Engineering**

- Validación de esquemas de DataFrames
- Integración con Prefect workflows
- Error handling profesional en pipelines

### **4. Settings Management**

- Configuración centralizada con TOML
- Validación de parámetros de ejecución
- Management de ambientes y settings

## 📈 Casos de Uso Aplicados

### 🔧 **Configuración de Pipelines**

- Validación de parámetros de ETL
- Configuración de joins y transformaciones
- Settings de procesamiento (streaming vs batch)

### 📊 **Validación de Datos**

- Esquemas de DataFrames
- Tipos de columnas y constraints
- Integridad referencial en joins

### ⚙️ **Settings Management**

- Configuración de modelos de ML
- Parámetros de ventanas deslizantes
- Settings de optimización

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Si tienes ideas para nuevos patrones de validación o mejoras en los ejercicios existentes:

1. Fork el proyecto
2. Crea una rama para tu feature (git checkout -b feature/nuevo-patron)
3. Commit tus cambios (git commit -m 'Agregar nuevo patrón de validación')
4. Push a la rama (git push origin feature/nuevo-patron)
5. Abre un Pull Request

## 👩‍💻 Sobre Mi Journey con Pydantic

Este repositorio documenta mi progreso en el dominio de validación de datos con Pydantic, mostrando cómo integré estas técnicas en pipelines reales de data engineering para garantizar calidad y confiabilidad en el procesamiento de datos.

**¿Preguntas o sugerencias?** ¡No dudes en abrir un issue!