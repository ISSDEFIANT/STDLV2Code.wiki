# Подсистемы

## Составные части корабля/станции из которых собирается корабль.

### Общие характеристики:
- Неуязвимость (IsInvisible: bool)
- Здоровье (HitPoints: float > 0)
- Скорость ремонта в секунду (RepairSpeed: float > 0)
- Стоимость
  - Дилитий (DilitiumCost: int > 0)
  - Титан (TitanCost: int > 0)
- Способности (Abilities: List< Ability >)

### Общие функции
- Получение урона (void DealDamage(float))

### Список подсистем
- [Импульсный двигатель](ImpulseDrive)
- [Варп-двигатель](WarpDrive)

[Шаблон для новых подсистем](SubsystemTemplate)