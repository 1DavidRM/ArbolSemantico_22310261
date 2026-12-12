Para compilar el programa:
python -m py_compile .\proposiciones.py .\interfaz.py

if ($LASTEXITCODE -eq 0) {
    python .\interfaz.py
}

