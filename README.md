# 🚗 Sistema de Gestão de Carros - Django

Este projeto é uma aplicação web desenvolvida em **Django** para gerir o registo de veículos. O sistema permite cadastrar carros com informações de Marca, Modelo e Ano, listando-os numa interface simples e amigável.

O projeto foca-se na estrutura **MVT (Model-View-Template)** do Django e na manipulação de formulários (`ModelForm`).

## 💻 Sobre o Projeto

A aplicação "Sistema de Carros" funciona como um catálogo digital. Numa única página, o utilizador pode preencher um formulário para adicionar um novo veículo e visualizar a tabela com todos os registos existentes na base de dados.

### 🚀 Tecnologias Utilizadas

* ![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
* ![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
* **SQLite3**: Base de dados padrão do Django.
* **HTML5 & CSS3**: Para a estruturação e estilo das templates.

## ⚙️ Funcionalidades

* **Registo de Carros**: Formulário para inserção de novos veículos.
    * Campos: *Marca*, *Modelo* e *Ano*.
* **Validação de Dados**: O sistema impede o registo de anos inválidos (o intervalo aceite é entre 1900 e 2100).
* **Listagem Automática**: Exibição imediata dos carros cadastrados, ordenados do mais recente (último inserido) para o mais antigo.
* **Interface Estilizada**: Utilização de ficheiros estáticos (CSS) para uma apresentação limpa.

## 📂 Estrutura do Projeto

A estrutura de pastas relevante é a seguinte:

* `sistema_carros/`: Configurações globais do projeto (`settings.py`, `urls.py`).
* `carros/`: A aplicação principal.
    * `models.py`: Define a estrutura da base de dados (Tabela `Carro`).
    * `forms.py`: Define o formulário `CarroForm` e as validações.
    * `views.py`: Contém a lógica de `cadastro_listagem` que gere o GET e POST.
    * `templates/carros/`: Contém o ficheiro HTML `cadastro_listagem.html`.
    * `static/css/`: Contém o ficheiro `style.css`.
* `db.sqlite3`: O ficheiro da base de dados.

## 🛠️ Como executar o projeto

### Pré-requisitos

Certifique-se de que tem o **Python** instalado na sua máquina.

### Passo a passo

1.  **Clone o repositório**:
    ```bash
    git clone [https://github.com/Felipe-GR98/crud_django.git](https://github.com/Felipe-GR98/crud_django.git)
    cd crud_django/Crud_Django-main
    ```

2.  **Crie um ambiente virtual (Opcional, mas recomendado)**:
    ```bash
    # Windows
    python -m venv venv
    .\venv\Scripts\activate

    # Linux/Mac
    python3 -m venv venv
    source venv/bin/activate
    ```

3.  **Instale o Django**:
    Como o ficheiro `requirements.txt` não foi fornecido, instale o Django manualmente:
    ```bash
    pip install django
    ```

4.  **Execute as Migrações**:
    Para garantir que a base de dados está configurada corretamente:
    ```bash
    python manage.py migrate
    ```

5.  **Inicie o Servidor**:
    ```bash
    python manage.py runserver
    ```

6.  **Aceda à Aplicação**:
    Abra o seu navegador e visite:
    `http://127.0.0.1:8000/`

## 👨‍💻 Autor

Desenvolvido por **Felipe Gonçalves Rodrigues**

* **GitHub**: [Felipe-GR98](https://github.com/Felipe-GR98)

---
*Este projeto foi desenvolvido para fins de aprendizagem e demonstração de conceitos básicos de Django.*
