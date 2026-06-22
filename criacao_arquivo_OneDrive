import psycopg2
import pandas as pd
import os
from openpyxl import load_workbook
from openpyxl.utils import get_column_letter
from openpyxl.worksheet.table import Table, TableStyleInfo

DB_CONFIG = {
    "host": "HOST_POSTER",
    "database": "DATA_POSTER",
    "user": "YOUR_USER",
    "password": "YOUR_PASSWORD",
    "port": 5432
}

PASTA_ONEDRIVE = r"LINK_DO_ONEDRIVE"
NOME_ARQUIVO = "funcionarios_senior.xlsx"

def exportar_funcionarios():
    print("Iniciando extração do banco da Senior...")
    
    query = """
        SELECT 
            CAST(codigo_matricula AS TEXT) as "Matricula", 
            nome as "NomeColaborador", 
            nome_cr as "Setor", 
            titulo_cargo as "Cargo",
            ctg_turno_escala as "Turno",
            CASE 
                WHEN genero = 'M' THEN 'Masculino'
                WHEN genero = 'F' THEN 'Feminino'
                ELSE 'Não informado'
            END as "Sexo",
            data_admissao as "DataAdmissao", 
            descricao_situacao as "Status",
            nome_filial as "Filial"
        FROM departamento_pessoal.dim_funcionarios
        WHERE descricao_situacao IN(
            'Trabalhando', 'Atestado Médico', 'Auxílio doença', 
            'Férias', 'Licença Maternidade', 'Acidente Trabalho'
        ) 
        AND nome_filial IN (
            'FRIGORIFICO BLJ', 'INDUSTRIALIZADORA BJ', 'ITAPISSUMA',
            'PAULISTA COMERCIAL', 'PAULISTA DEPOSITO', 'PESQUEIRA'
        );
    """
    
    try:
        conn = psycopg2.connect(**DB_CONFIG)
        df = pd.read_sql_query(query, conn)
        conn.close()
        print(f"Registros extraídos: {len(df)}")

        # Higienização da Matrícula
        df['Matricula'] = df['Matricula'].astype(str).str.strip()
        df = df[df['Matricula'].notna() & (df['Matricula'] != '') & (df['Matricula'] != 'nan')]

        # Higienização dos demais campos
        df['Sexo'] = df['Sexo'].astype(str).str.strip()
        for col in ['NomeColaborador', 'Setor', 'Cargo', 'Turno', 'Status', 'Filial']:
            if col in df.columns:
                df[col] = df[col].astype(str).str.strip()

        # Diagnóstico
        print(f"Tipo da Matrícula: {df['Matricula'].dtype}")
        print(f"Exemplo de valores: {df['Matricula'].head(5).tolist()}")
        duplicatas = df['Matricula'].duplicated().sum()
        print(f"Matrículas duplicadas no banco: {duplicatas}")

        if not os.path.exists(PASTA_ONEDRIVE):
            print(f"ERRO: Pasta não encontrada: {PASTA_ONEDRIVE}")
            return

        caminho_completo = os.path.join(PASTA_ONEDRIVE, NOME_ARQUIVO)
        tamanho_bloco = 700

        # Cria o arquivo se não existir
        if not os.path.exists(caminho_completo):
            from openpyxl import Workbook
            Workbook().save(caminho_completo)
            print("Arquivo criado pela primeira vez.")

        wb = load_workbook(caminho_completo)

        for i, bloco in enumerate(range(0, len(df), tamanho_bloco)):
            df_bloco = df.iloc[bloco:bloco + tamanho_bloco].copy()
            df_bloco['Matricula'] = df_bloco['Matricula'].astype(str).str.strip()
            nome_aba = f"Parte_{i+1}"

            # Remove aba se existir e recria
            if nome_aba in wb.sheetnames:
                del wb[nome_aba]
            ws = wb.create_sheet(nome_aba)

            # Escreve cabeçalho
            for col_idx, col_name in enumerate(df_bloco.columns, start=1):
                ws.cell(row=1, column=col_idx, value=col_name)

            # Escreve dados e força Matrícula como texto
            mat_col = df_bloco.columns.get_loc('Matricula') + 1
            for row_idx, row in enumerate(df_bloco.itertuples(index=False), start=2):
                for col_idx, value in enumerate(row, start=1):
                    cell = ws.cell(row=row_idx, column=col_idx, value=value)
                    if col_idx == mat_col:
                        cell.number_format = '@'
                        cell.value = str(value)

            # Recria a tabela formatada
            ultima_col = get_column_letter(len(df_bloco.columns))
            ultima_linha = len(df_bloco) + 1
            ref = f"A1:{ultima_col}{ultima_linha}"
            tabela = Table(displayName=f"Tabela_{i+1}", ref=ref)
            tabela.tableStyleInfo = TableStyleInfo(
                name="TableStyleMedium9",
                showFirstColumn=False,
                showLastColumn=False,
                showRowStripes=True,
                showColumnStripes=False
            )
            ws.add_table(tabela)

            print(f"Aba '{nome_aba}': {len(df_bloco)} registros.")

        wb.save(caminho_completo)
        print(f"\nSucesso! {len(df)} registros exportados para {caminho_completo}")
        
    except Exception as e:
        print(f"Erro: {e}")

if __name__ == "__main__":
    print("--- INICIANDO ROTINA DE EXTRAÇÃO LOCAL ---")
    exportar_funcionarios()
    print("--- ROTINA FINALIZADA ---")
