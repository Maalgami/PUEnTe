# PUEnTe

Optimization Project about Thermal Energy Units (TEUs)

## Authors

- Marcelo Alejandro García Millán
- Johan Sebastián Tombe Campo
- César Alejandro Grijalba Zuñiga
- Alejandro Chará Garcia

## Requirements

- Python
- MiniZinc
- MiniZinc added to the $PATH variable

## Instructions

1. Run the following command in the project root folder:

   ```
   py ./PUEnTeGUIFuentes/main.py
   ```

2. With the butotn "Abrir Navegador de Archivos", select the problem instance you wish to solve, you can choose from  ```DatosPUEnTe``` or ``MisInstancias``` folders.

3. Generate the .dzn data model with the "Guardar y Generar dzn" button.

4. Run the model with the "Ejecutar Modelo" button, this can take some time because of the nature of the problem.

5. If everything was done correctly, a new window should pop up showing the solution cost and the TEUs' power matrix in the planning horizon.
