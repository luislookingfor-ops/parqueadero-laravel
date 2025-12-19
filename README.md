<p align="center"><a href="https://laravel.com" target="_blank"><img src="https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg" width="400" alt="Laravel Logo"></a></p>

<p align="center">
<a href="https://github.com/laravel/framework/actions"><img src="https://github.com/laravel/framework/workflows/tests/badge.svg" alt="Build Status"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/dt/laravel/framework" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/v/laravel/framework" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/laravel/framework"><img src="https://img.shields.io/packagist/l/laravel/framework" alt="License"></a>
</p>

## Tarea - Desarrollo en Plataformas

**Estudiante:** Jorge Luis Corrales

**Fecha:** 19/12/2025

**Paralelo:**

## Mis Decisiones de Diseño

**1. Tabla**
**Nombre de la tabla:** Vehiculos

Campos:

<img width="2021" height="716" alt="image" src="https://github.com/user-attachments/assets/1dd9ec5f-38f1-4a7c-95e8-1a9bece2ab83" />

**2. Tipos de vehículo**
   - Automóvil
     
   - Camioneta
     
   - Motocicleta
     
**4. ¿Se puede eliminar registros?**

Si, existe la funcionalidad de eliminar un registro. Pero como regla de negocio en un sistema
lo mas correcto sería mantener el registro del tipo de vehículo (añadiendo un campo de estado o boolean para ver si el tipo de vehiculo esta o no ese momento), ya que si existe un reingreso del vehiculo solo activar el campo boolean.


