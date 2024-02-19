# Code Example Prediction ML

## 1.Простой код
import pandas as pd
from sklearn.model_selection import train_test_split, TimeSeriesSplit
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error
import numpy as np

### Загрузка данных
data = pd.read_csv('property_data.csv')

### Предобработка данных
features = ['bedrooms', 'bathrooms', 'sqft_living', 'sqft_lot', 'floors', 'waterfront', 'view', 'condition', 'grade', 
            'sqft_above', 'sqft_basement', 'yr_built', 'yr_renovated', 'zipcode', 'lat', 'long', 'sqft_living15', 'sqft_lot15']
X = data[features]
y = data['price']

### Разделение на обучающую и тестовую выборки
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

### Нормализация данных
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

### Обучение модели
model = LinearRegression()
model.fit(X_train, y_train)

### Прогнозирование стоимости через 3, 6 и 12 месяцев
future_months = [3, 6, 12]
future_data = pd.DataFrame(columns=features)

### Создаем данные для прогноза, например, добавляем 3, 6 и 12 месяцев вперед, учитывая среднее изменение стоимости
mean_increase = y_train[-1] / len(y_train)
for month in future_months:
    future_data = future_data.append(data.iloc[-1].copy())
    future_data.iloc[-1]['price'] += mean_increase * month

### Приведение данных к нормализованному виду
future_data = scaler.transform(future_data)

### Производим прогноз
predictions = model.predict(future_data)

for i, month in enumerate(future_months):
    print(f"Прогнозированная стоимость через {month} месяцев: ${predictions[i]:.2f}")
## 2. Код с временными рядами 

import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from statsmodels.tsa.arima.model import ARIMA
from statsmodels.tsa.statespace.sarimax import SARIMAX
from fbprophet import Prophet
from sklearn.metrics import mean_squared_error

### Загрузка данных
data = pd.read_csv('property_data.csv')

### Предобработка данных
features = ['bedrooms', 'bathrooms', 'sqft_living', 'sqft_lot', 'floors', 'waterfront', 'view', 'condition', 'grade', 
            'sqft_above', 'sqft_basement', 'yr_built', 'yr_renovated', 'zipcode', 'lat', 'long', 'sqft_living15', 'sqft_lot15']
X = data[features]
y = data['price']

### Добавляем столбец с датой для временных рядов
if 'date' not in data.columns:
    data['date'] = pd.to_datetime('01-01-2000') + pd.to_timedelta(data.index, unit='M')

### Разделение на обучающую и тестовую выборки
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=42)

### Нормализация данных
scaler = StandardScaler()
X_train = scaler.fit_transform(X_train)
X_test = scaler.transform(X_test)

### Обучение ML моделей
models = {'RandomForest': RandomForestRegressor(n_estimators=100, random_state=42),
           'GradientBoosting': GradientBoostingRegressor(random_state=42)}

for name, model in models.items():
    model.fit(X_train, y_train)
    y_pred_ml = model.predict(X_test)
    print(f"{name} MSE: {mean_squared_error(y_test, y_pred_ml):.2f}")

### Обучение временных рядов
y_train_ts = pd.Series(y_train.values, index=data['date'][:len(y_train)])
y_test_ts = pd.Series(y_test.values, index=data['date'][len(y_train):])

### ARIMA
arima = ARIMA(y_train_ts, order=(5, 1, 0))
arima_fit = arima.fit()
y_pred_arima = arima_fit.forecast(steps=len(y_test_ts))

### SARIMA
sarima = SARIMAX(y_train_ts, order=(1, 1, 1), seasonal_order=(1, 1, 0, 12))
sarima_fit = sarima.fit()
y_pred_sarima = sarima_fit.forecast(steps=len(y_test_ts))

### Prophet
df_prophet = data[['date', 'price']].rename(columns={'date': 'ds', 'price': 'y'})
prophet = Prophet()
prophet.fit(df_prophet)
future = prophet.make_future_dataframe(periods=len(y_test_ts) + 1)
y_pred_prophet = prophet.predict(future)[-len(y_test_ts):]['yhat']

### Прогнозирование стоимости через 3, 6 и 12 месяцев
future_months = [3, 6, 12]
future_dates = [data['date'].iloc[-1] + pd.DateOffset(months=month) for month in future_months]

### Создаем данные для прогноза, учитывая среднее изменение стоимости
mean_increase = y_train_ts[-1] / len(y_train_ts)
future_data = pd.DataFrame({'date': future_dates, 'price': [mean_increase * month for month in future_months]})

### Приведение данных к нормализованному виду
future_data = scaler.transform(future_data)

### Производим прогноз с использованием ML моделей
predictions_ml = [models[model].predict(future_data)[0] for model in models]

### Производим прогноз с использованием временных рядов
predictions_arima = arima_fit.forecast(steps=len(future_dates))['mean']
predictions_sarima = sarima_fit.forecast(steps=len(future_dates))['mean']
predictions_prophet = prophet.predict(future_dates.to_frame('ds'))['yhat']

### Вывод прогнозов через 3, 6 и 12 месяцев для всех моделей
for month, date in enumerate(future_dates, start=1):
print(f"\nПрогнозированная стоимость через {month} месяц ({date.date()}):")
print(f" - RandomForest: ${predictions_ml[month-1]:.2f}")
print(f" - GradientBoosting: ${predictions_ml[month-1]:.2f}")
print(f" - ARIMA: ${predictions_arima[month-1]:.2f}")
print(f" - SARIMA: ${predictions_sarima[month-1]:.2f}")
print(f" - Prophet: ${predictions_prophet[month-1]:.2f}")
Обратите внимание, что прогнозы временных рядов ARIMA, SARIMA и Prophet основаны на изменении средней стоимости, в отличие от ML моделей,
которые используют информацию о характеристиках недвижимости. Это может быть неоптимальным подходом, и для более точного прогноза
можно использовать более продвинутые модели временных рядов, учитывая характеристики недвижимости.
Для этого вам может потребоваться создать дополнительную модель, которая объединяет временной ряд и характеристики недвижимости.
Например, вы можете использовать настройку временного ряда с дополнительными признаками (см. X_train, X_test) или применить более продвинутые методы, такие как state-space модели.
Важно помнить, что эти прогнозы являются приблизительными и их точность зависит от качества данных, подходящей модели и настройки параметров.
