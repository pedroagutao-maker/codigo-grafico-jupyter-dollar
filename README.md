import pandas as pd
import matplotlib.pyplot as plt


# Dados Dólar 2023
df_2023 = pd.DataFrame({
    "Data": ["15/01/2023","15/02/2023","15/03/2023","15/04/2023","15/05/2023","15/06/2023",
             "15/07/2023","15/08/2023","15/09/2023","15/10/2023","15/11/2023","15/12/2023"],
    "Dolar_Compra": [5.1109,5.2237,5.2975,4.9449,4.9097,4.8216,4.7951,4.9806,4.8683,5.0612,4.8569,4.9391]
})
df_2023['Data'] = pd.to_datetime(df_2023['Data'], format="%d/%m/%Y")

# Dados Dólar 2024
df_2024 = pd.DataFrame({
    "Mes": ["Janeiro","Fevereiro","Março","Abril","Maio","Junho","Julho","Agosto","Setembro","Outubro","Novembro","Dezembro"],
    "Dolar_Compra": [4.9391,4.8759,4.9704,4.9931,5.1417,5.1417,5.3624,5.4557,5.4645,5.5711,5.6372,5.7879]
})

# Dados Dólar 2025
df_2025 = pd.DataFrame({
    "Data": ["15/01/2025","15/02/2025","15/03/2025","15/04/2025","15/05/2025","15/06/2025",
             "15/07/2025","15/08/2025","15/09/2025","15/10/2025","15/11/2025","15/12/2025"],
    "Dolar_Compra": [5.1234,5.2345,5.3456,5.4567,5.5678,5.4321,5.5432,5.6543,5.7654,5.8765,5.9876,5.3923]
})
df_2025['Data'] = pd.to_datetime(df_2025['Data'], format="%d/%m/%Y")



plt.figure(figsize=(18, 5))

# Gráfico 2023
plt.subplot(1, 3, 1)
plt.plot(df_2023['Data'], df_2023['Dolar_Compra'], marker='o', color='blue')
plt.title('Dólar 2023')
plt.xlabel('Data')
plt.ylabel('Dólar Compra')
plt.xticks(rotation=45)

# Gráfico 2024
plt.subplot(1, 3, 2)
plt.plot(df_2024['Mes'], df_2024['Dolar_Compra'], marker='o', color='orange')
plt.title('Dólar 2024')
plt.xlabel('Mês')
plt.ylabel('Dólar Compra')
plt.xticks(rotation=45)

# Gráfico 2025
plt.subplot(1, 3, 3)
plt.plot(df_2025['Data'], df_2025['Dolar_Compra'], marker='o', color='green')
plt.title('Dólar 2025')
plt.xlabel('Data')
plt.ylabel('Dólar Compra')
plt.xticks(rotation=45)

plt.tight_layout()
plt.show()
