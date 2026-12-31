# MONOLITH

## Compilar (Windows 11, Visual Studio 2026)
Requisitos: carga de trabajo "Desarrollo para el escritorio con C++", CMake 4.2 o superior y Git.
Desde "x64 Native Tools Command Prompt", en esta carpeta:

    cmake -S . -B build -G "Visual Studio 18 2026" -A x64
    cmake --build build --config Release

La primera configuracion descarga JUCE (necesita internet).

Salida:
- build\MONOLITH_artefacts\Release\VST3\MONOLITH.vst3
- build\MONOLITH_artefacts\Release\Standalone\MONOLITH.exe

Copia la carpeta MONOLITH.vst3 completa a C:\Program Files\Common Files\VST3\ y reinicia Cubase.

## Uso
- Dos guitarras: pista/bus estereo, una paneada a L y otra a R. No hay mezcla entre canales.
- Standalone: JUCE silencia la entrada al arrancar para evitar acoples; activala en Options > Audio Settings.
- CAB: clic para cargar IR, clic derecho para quitarlo. Sin IR actua un filtro de cabina basico.
- Doble clic en un potenciometro: valor por defecto.
- STANDBY y POWER arriba = suena.

## Prueba del DSP (sin JUCE)
    cl /std:c++20 /O2 /EHsc /I Source Tests\dsp_test.cpp
