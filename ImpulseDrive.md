# Импульсный двигатель

## Низкоскоростной двигатель

- Характкристики
  - Скорость передвижения (MaxSpeed: float)
  - Ускорение (MaxAcceleration: float)
  - Скорость поворота (RotationSpeed: float)
- Параметры
  - Текущая скорость (CurrentSpeed: float)
  - Передвигается ли (IsMoveng: bool)
- Функции
  - Приложить силу (void AppliForce(Vector3))
  - Повернуть (void Rotate(Vector3))
- Способности: нет.

### Вариации
- Обычный (BasicImpulseDrive)
  - Разгоняет корабль только по направлению носа корабля.
- Борг (BorgImpulseDirve)
  - Разгоняет корабль в любую сторону.