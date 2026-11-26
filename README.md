from datetime import datetime
import time
import pandas as pd
import requests
import streamlit as st

# Configuração da página
st.set_page_config(
    page_title="EcoHub - Tecnologia & Meio Ambiente",
    page_icon="🌍",
    layout="wide",
)

# Inicializa variáveis de memória da sessão
if "historico" not in st.session_state:
    st.session_state.historico = []
if "co2_total" not in st.session_state:
    st.session_state.co2_total = 0


def buscar_coordenadas(cidade):
    url_geo = f"https://geocoding-api.open-meteo.com/v1/search?name={cidade}&count=1&language=pt&format=json"
    resposta = requests.get(url_geo, timeout=10).json()
    if "results" not in resposta:
        return None
    local = resposta["results"][0]
    return (
        local["latitude"],
        local["longitude"],
        local["name"],
        local.get("country", ""),
    )


# --- BARRA LATERAL ---
with st.sidebar:
    st.header("⚙️ Configurações Globais")
    cidade_input = st.text_input("🌍 Cidade:", value="São Paulo")
    limite_sol = st.slider("☀️ Mínimo de Sol (W/m²):", 50, 600, 200)
    limite_vento = st.slider("💨 Mínimo de Vento (km/h):", 5, 60, 25)
    st.divider()
    st.caption(
        "Desenvolvido com Python + Streamlit usando dados climáticos abertos."
    )

# --- CABEÇALHO PRINCIPAL ---
st.title("🌍 EcoHub: Tecnologia Contra as Mudanças Climáticas")
st.markdown(
    "Uma plataforma interativa para **otimização energética**, **cálculo de impacto** e **hábitos sustentáveis**."
)

# Criação das 3 Abas
aba1, aba2, aba3 = st.tabs([
    "⚡ Monitor de Servidor (Green Code)",
    "👣 Calculadora de Carbono",
    "🏅 Missões Sustentáveis",
])

# ==============================================================================
# ABA 1: MONITOR DE ENERGIA LIMPA (SERVIDOR)
# ==============================================================================
with aba1:
    if cidade_input:
        try:
            local = buscar_coordenadas(cidade_input)
            if not local:
                st.error(
                    f"Cidade '{cidade_input}' não encontrada. Tente outro nome."
                )
            else:
                lat, lon, nome_oficial, pais = local
                url_clima = (
                    f"https://api.open-meteo.com/v1/forecast?"
                    f"latitude={lat}&longitude={lon}&"
                    f"current=shortwave_radiation,is_day,wind_speed_10m&"
                    f"hourly=shortwave_radiation,wind_speed_10m&forecast_days=1"
                )
                dados = requests.get(url_clima, timeout=10).json()
                atual = dados["current"]

                sol = atual["shortwave_radiation"]
                de_dia = atual["is_day"]
                vento = atual["wind_speed_10m"]

                tem_solar = de_dia == 1 and sol >= limite_sol
                tem_eolica = vento >= limite_vento
                energia_limpa = tem_solar or tem_eolica

                # Descobre o melhor horário de sol do dia
                radiacoes = dados["hourly"]["shortwave_radiation"]
                horarios = dados["hourly"]["time"]
                maior_sol = max(radiacoes)
                melhor_hora = horarios[radiacoes.index(maior_sol)].split("T")[1]

                st.subheader(
                    f"📍 Matriz Energética Agora em {nome_oficial} ({pais})"
                )
                col1, col2, col3, col4 = st.columns(4)
                col1.metric("☀️ Radiação Solar", f"{sol} W/m²")
                col2.metric("💨 Velocidade do Vento", f"{vento} km/h")
                col3.metric(
                    "🔋 Status da Rede",
                    "Energia Limpa ✅" if energia_limpa else "Baixa Geração ⚠️",
                )
                col4.metric(
                    "🌍 CO₂ Evitado (Sessão)",
                    f"{st.session_state.co2_total} g",
                )

                st.divider()

                col_acao, col_grafico = st.columns([1, 2])

                with col_acao:
                    st.subheader("🖥️ Controle do Servidor")
                    if energia_limpa:
                        fonte = (
                            "Energia Solar ☀️"
                            if tem_solar
                            else "Energia Eólica 💨"
                        )
                        st.success(
                            f"**Sinal Verde!** Boa geração via **{fonte}**."
                        )
                    else:
                        st.warning(
                            f"**Sinal Amarelo!** Pouca geração agora.\n\n💡 Melhor horário solar hoje: **{melhor_hora}** ({maior_sol} W/m²)."
                        )

                    if st.button(
                        "🚀 Executar Tarefa Pesada (Backup / IA)",
                        use_container_width=True,
                    ):
                        with st.spinner("Processando dados no servidor..."):
                            time.sleep(1.2)

                        agora = datetime.now().strftime("%H:%M:%S")
                        if energia_limpa:
                            st.session_state.co2_total += 45
                            st.session_state.historico.append({
                                "Hora": agora,
                                "Cidade": nome_oficial,
                                "Status": f"Executado ({fonte})",
                                "CO2 Evitado (g)": 45,
                            })
                            st.toast(
                                "Tarefa concluída com energia limpa! +45g CO₂ evitados."
                            )
                            st.rerun()
                        else:
                            st.session_state.historico.append({
                                "Hora": agora,
                                "Cidade": nome_oficial,
                                "Status": "Executado em horário poluente",
                                "CO2 Evitado (g)": 0,
                            })
                            st.toast(
                                "Tarefa rodada sem energia limpa (0g CO₂ evitados)."
                            )
                            st.rerun()

                    # Mini mapa da cidade pesquisada
                    st.markdown("**🗺️ Localização Monitorada:**")
                    df_mapa = pd.DataFrame({"lat": [lat], "lon": [lon]})
                    st.map(df_mapa, zoom=9)

                with col_grafico:
                    st.subheader("📈 Previsão de Energia nas Próximas 24h")
                    horas_formatadas = [
                        h.split("T")[1] for h in dados["hourly"]["time"]
                    ]
                    df_previsao = pd.DataFrame({
                        "Hora": horas_formatadas,
                        "Sol (W/m²)": dados["hourly"]["shortwave_radiation"],
                        "Vento (km/h)": dados["hourly"]["wind_speed_10m"],
                    }).set_index("Hora")
                    st.line_chart(df_previsao)

                if st.session_state.historico:
                    st.divider()
                    st.subheader("📋 Histórico de Execuções da Sessão")
                    st.dataframe(
                        pd.DataFrame(st.session_state.historico),
                        use_container_width=True,
                        hide_index=True,
                    )

        except requests.exceptions.RequestException:
            st.error("Erro de conexão com a internet. Tente novamente.")

# ==============================================================================
# ABA 2: CALCULADORA DE PEGADA DE CARBONO PESSOAL
# ==============================================================================
with aba2:
    st.subheader("👣 Descubra sua Pegada de Carbono Mensal")
    st.write(
        "Ajuste os controles abaixo de acordo com a sua rotina semanal para calcular seu impacto:"
    )

    c1, c2 = st.columns(2)
    with c1:
        km_carro = st.slider(
            "🚗 Km percorridos de carro/moto por semana:", 0, 500, 50
        )
        horas_pc = st.slider(
            "💻 Horas usando PC gamer ou Ar-Condicionado por dia:", 0, 16, 4
        )
    with c2:
        refeicoes_carne = st.slider(
            "🥩 Refeições com carne vermelha por semana:", 0, 14, 5
        )
        banho_min = st.slider(
            "🚿 Tempo médio de banho quente (minutos/dia):", 3, 30, 10
        )

    # Cálculos estimados de emissão mensal (kg de CO2)
    co2_transporte = km_carro * 4 * 0.18
    co2_energia = (horas_pc * 30 * 0.08) + (banho_min * 30 * 0.05)
    co2_alimentacao = refeicoes_carne * 4 * 3.5
    co2_mes_total = round(co2_transporte + co2_energia + co2_alimentacao, 1)

    # Cada árvore absorve em média ~1.8 kg de CO2 por mês (cerca de 22 kg/ano)
    arvores_necessarias = max(1, round(co2_mes_total / 1.8))

    st.divider()
    m1, m2, m3 = st.columns(3)
    m1.metric("🏭 Emissão Mensal Estimada", f"{co2_mes_total} kg de CO₂")
    m2.metric(
        "🌳 Árvores para Compensar", f"{arvores_necessarias} árvores/mês"
    )
    m3.metric(
        "📊 Maior Vilão da sua Rotina",
        "Alimentação 🥩"
        if co2_alimentacao >= max(co2_transporte, co2_energia)
        else (
            "Transporte 🚗" if co2_transporte >= co2_energia else "Energia ⚡"
        ),
    )

    # Gráfico de barras mostrando de onde vem a poluição
    df_pegada = pd.DataFrame({
        "Categoria": ["Transporte", "Energia Elétrica", "Alimentação"],
        "Emissão (kg CO₂)": [co2_transporte, co2_energia, co2_alimentacao],
    }).set_index("Categoria")
    st.bar_chart(df_pegada)

# ==============================================================================
# ABA 3: MISSÕES E GAMIFICAÇÃO SUSTENTÁVEL
# ==============================================================================
with aba3:
    st.subheader("🏅 Desafio Diário: Suba seu Nível Sustentável")
    st.write(
        "Marque as atitudes que você já pratica ou fez hoje para ganhar pontos:"
    )

    missoes = [
        ("💧 Tomei banho rápido (menos de 8 minutos)", 15),
        ("🔌 Tirei aparelhos da tomada / apaguei luzes vazias", 10),
        ("🚲 Fui a pé, de bike ou transporte público hoje", 25),
        ("🥗 Fiz pelo menos uma refeição sem carne vermelha", 20),
        ("♻️ Separei o lixo reciclável corretamente", 15),
        ("🛍️ Usei garrafa reutilizável ou ecobag (zero plástico)", 15),
    ]

    pontos = 0
    for texto, valor in missoes:
        if st.checkbox(f"{texto} (+{valor} pts)"):
            pontos += valor

    st.divider()
    st.progress(pontos / 100)

    if pontos == 0:
        nivel = "🌱 Semente (Marque suas ações acima para começar!)"
    elif pontos <= 40:
        nivel = "🌿 Broto Sustentável (Bom começo, continue assim!)"
    elif pontos <= 75:
        nivel = "🌳 Árvore Forte (Você já faz muita diferença!)"
    else:
        nivel = "🌍 Guardião do Planeta (Impacto máximo atingido!)"

    st.metric("⭐ Pontuação Atual", f"{pontos} / 100 pontos", delta=nivel)
