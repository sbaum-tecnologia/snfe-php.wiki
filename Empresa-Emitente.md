# **Criar Empresa**

Neste exemplo iremos criar uma nova empresa.

Usar o putenv para setar o TOKEN do SNFe:

`putenv('SNFE_TOKEN=XXX');`

`putenv('SNFE_TOKEN_SECRET=YYYY');`

É necessário criar o serviço para comunicação com a API:

`$ServiceEmpresas = new SNFe\Empresas();`

Para criar a Empresa a API espera uma array com os seguintes dados:

`$empresaNova = [`<br>
    `'razao_social'=>'',`<br>
    `'nome_fantasia'=>'',`<br>
    `'cnpj'=>'12.345.678/0001-90',`<br>
    `'endereco'=>'',`<br>
    `'numero'=>'',`<br>
    `'complemento'=>'',`<br>
    `'bairro'=>'',`<br>
    `'cidade'=>'',`<br>
    `'estado'=>'',`<br>
    `'cep'=>'',`<br>
    `'responsavel_nome'=>'XXXXXXXXXXXXXX',`<br>
    `'responsavel_email'=>'xx@xx.com',`<br>
    `'responsavel_telefone'=>'(99)9999-9999',`<br>
`];`

São obrigatórios os campos CNPJ, RESPONSAVEL_NOME, RESPONSAVEL_EMAIL, RESPONSAVEL_TELEFONE. Caso não sejam enviados os demais campos o SNFe irá buscar estes dados no cadastro da SRF.

`$ret = $ServiceEmpresas->create(['data'=>$empresaNova]);`

Em caso de sucesso a API irá retornar o objeto criado com a ID. A ID será necessário nos demais processos de emissão dos documentos fiscais. No caso de o SNFe ter que buscar os dados no cadastro da SRF, este objeto ainda não terá todos os dados preenchidos. Em caso falha a API levantará uma exceção.

# **Criar Certificado**

A API trabalha com o certificado tipo A1 (eCNPJ ou NFe), arquivo do tipo .pfx,  e para a emissão dos documentos fiscais precisamos criar o certificado e após isto vincular a empresa. Um certificado pode ser vinculado a mais de uma empresa (Matriz e Filiais), por isto a API faz a criação em dois passos.

É necessário criar o serviço para comunicação com a API: 

`$ServiceCertificados = new SNFe\Certificados();`

Para criar o Certificado a API espera uma array com os seguintes dados:

`$certificadoNovo = [`
    `'pass'=>'SENHA_DO_CERTIFICADO',`
    `'conteudo'=>'CONTEUDO_DO_CERTIFICADO'`
`];`

Os dois campos são obrigatórios. O campo CONTEUDO deve ser uma string codificada em base64.

`$ret = $ServiceCertificados->create(['data'=>$certificadoNovo]);`

Em caso de sucesso a API irá retornar o objeto criado com a ID.

# **Vincular Certificado**

Agora vamos vincular o Certificado com a Empresa.

É necessário criar o serviço para comunicação com a API: 

`$ServiceCertificadosEmpresas = new SNFe\CertificadosEmpresas();`

Para vincular o Certificado com a Empresa a API espera uma array com os seguintes dados:

`$certificadoEmpresaNovo = [`
    `'certificados_id'=>'ID_CERTIFICADO_NA_API',`
    `'empresas_id'=>'ID_EMPRESA_NA_API'`
`];`

`$ret = $ServiceCertificadosEmpresas->create(['data'=>$certificadoEmpresaNovo]);`

# **Parâmetros Fiscais**

Após termos criado a Empresa, vinculado o Certificado com a Empresa, precisamos passar os Parâmetros Fiscais para que a Empresa esteja apta a emitir seus documentos fiscais.

É necessário criar o serviço para comunicação com a API: 

`$ServiceEmpresasInvoice = new SNFe\EmpresasInvoice();`

Para criar os Parâmetros Fiscais a API espera uma array com os seguintes dados:

`$empresaInvoiceNovo = [`<br>
    `'empresas_id'=>'ID_EMPRESA_NA_API',`<br>
    `'tp_tpImp'=>'Formato de Impressão do DANFE, Inteiro conforme as opções seguintes (0=>'0-Sem geração de 
                  DANFE',1=>'1-DANFE normal, Retrato',2=>'2-DANFE normal, Paisagem',3=>'3-DANFE 
                  Simplificado',4=>'4-DANFE NFC-e',5=>'5-DANFE NFC-e em mensagem eletrônica ),`>br>
    `'tp_tpEmis'=>'Forma de Emissão, Inteiro conforme as opções seguintes (1=>'1-Emissão normal (não em 
                  contingência)',2=>' 2-Contingência FS-IA, com impressão do DANFE em formulário de segurança',3=>'3-
                  Contingência SCAN (Sistema de Contingência do Ambiente Nacional) ',4=>'4-Contingência DPEC (Declaração 
                  Prévia da Emissão em Contingência)',5=>'5-Contingência FS-DA, com impressão do DANFE em formulário de 
                  segurança',6=>'6-Contingência SVC-AN (SEFAZ Virtual de Contingência do AN)',7=>'7-Contingência SVC-RS 
                  (SEFAZ Virtual de Contingência do RS)',9=>'9-Contingência off-line da NFC-e')',`<br>
     `'tp_Amb'=>'Identificação do Ambiente, Inteiro conforme as opções seguintes('1'=>'1-Produção','2'=>'2-Homologação'),`<br>
     `'telefone'=>'Telefone para impressão na DANFE,`<br>
     `'email'=>'E-mail para impressão na DANFE,`<br>
     `'serie_55'=>'Série - NFe (INTEIRO) ,`<br>
     `'serie_65'=>'Série - NFCe (INTEIRO),`<br>
     `'tp_CRT'=>'Código de Regime Tributário, Inteiro conforme as opções seguintes (1=>'1-Simples Nacional',2=>'2-Simples 
                Nacional excesso de sub-limite de receita bruta',3=>'3-Regime Normal'),`<br>
     `'inscricao_estadual'=>'INSC_ESTADUAL,`<br>
     `'endereco'=>'Logradouro para impressão na DANFE,`<br>
     `'numero'=>'Número do logradouro para impressão na DANFE,`<br>
     `'complemento'=>'Complemento do endereço para impressão na DANFE,`<br>
     `'bairro'=>'Bairro para impressão na DANFE,`<br>
     `'cep'=>'CEP para impressão na DANFE,`<br>
     `'pais_id'=>'Código IBGE do País,`<br>
     `'estado_id'=>'Código IBGE do Estado,`<br>
     `'cidade_id'=>'Código IBGE da Cidade,`<br>
     `'nfce_id_token'=>'Código IBGE da Cidade,`<br>
     `'nfce_token'=>'Código IBGE da Cidade,`<br>
`];`

`$ret = $ServiceEmpresasInvoice->create(['data'=>$empresaInvoiceNovo]);`
