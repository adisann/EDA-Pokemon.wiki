### Welcome to the EDA-Pokemon wiki!

***

Pada proyek ini akan menggunakan dataset yang tersedia di kaggle: https://www.kaggle.com/datasets/rounakbanik/pokemon/data, dimana dalam dataset hanya ada pokemon sampai generasi ke 7, dan memiliki sekitar 41 kolom, tetapi disini tidak akan menggunakan semua kolom tersebut. Penjelasan dataset yang lebih rinci bisa dilihat pada kaggle di atas.

# Pokemon EDA

## 
Penjelasan kolom:

*   name: The English name of the Pokemon
*   japanese_name: The Original Japanese name of the Pokemon
*   pokedex_number: The entry number of the Pokemon in the National Pokedex
*   percentage_male: The percentage of the species that are male. Blank if the Pokemon is genderless.
*   type1: The Primary Type of the Pokemon
*   type2: The Secondary Type of the Pokemon
*   classification: The Classification of the Pokemon as described by the Sun and Moon Pokedex
*   height_m: Height of the Pokemon in metres
*   weight_kg: The Weight of the Pokemon in kilograms
*   capture_rate: Capture Rate of the Pokemon
*   base_egg_steps: The number of steps required to hatch an egg of the Pokemon
*   abilities: A stringified list of abilities that the Pokemon is capable of having
*   experience_growth: The Experience Growth of the Pokemon
*   base_happiness: Base Happiness of the Pokemon
*   against_?: Eighteen features that denote the amount of damage taken against an attack of a particular type
*   hp: The Base HP of the Pokemon
*   attack: The Base Attack of the Pokemon
*   defense: The Base Defense of the Pokemon
*   sp_attack: The Base Special Attack of the Pokemon
*   sp_defense: The Base Special Defense of the Pokemon
*   speed: The Base Speed of the Pokemon
*   generation: The numbered generation which the Pokemon was first introduced
*   is_legendary: Denotes if the Pokemon is legendary.

Dimana, kolom yang digunakan pada visualisasi ini adalah:
["name", "abilities", "classification", "type1", "type2", "attack", "hp", "defense", "speed", "generation", "base_happiness", "capture_rate", "experience_growth", sp_attack", "sp_defense", "is_legendary"]


## Implementasi dalam Python

```python

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
import plotly.graph_objects as go
from scipy import stats
from math import sqrt

df = pd.read_csv("https://raw.githubusercontent.com/adisann/EDA-Pokemon/refs/heads/main/pokemon.csv")
print(df.head())

```

![image](https://github.com/user-attachments/assets/bb8821e8-2b1c-42d0-a2e1-f9ff28a9fe7c)



## Data Cleaning
Pada proses data cleaning, yang dilakukan adalah mengisi nilai type2 pada pokemon dengan nilai "None" karena tidak semua pokemon memiliki type2.