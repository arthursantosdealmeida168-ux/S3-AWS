Apresentação da Seção 1: Amazon Elastic Block Store (Amazon EBS).
//

O Amazon EBS disponibilizar volumes de armazenamento persistente em blocos para usar instãncias EC2. Armazenamento persistente é qualquer dispositivo de armazenamento de dados que retém dados após a alimentação desse dispositivo ser desligada. Às vezes, ele também é chamado de armazenamento não volátil.

Cada volume do Amazon EBS é replicado automaticamente em sua zona de disponibilidade para proteger você contra falhas de componente. Ele foi projetado para oferecer alta disponibilidade e durabilidade. Os volumes do Amazon EBS oferecem o desempenho consistente e de baixa latência necessária para executar suas cargas de trabalho.

Com o Amazon EBS, você pode ajustar a escala do seu uso em poucos minutos, pagando um preço baixo apenas pelo que você provisiona.

<img width="632" height="354" alt="Captura de tela 2026-05-06 152803" src="https://github.com/user-attachments/assets/aaca4c08-c6ca-4a93-89dc-7cc14d1b1fb6" />

Com o armazenamento em bloco, você altera apenas o bloco que contém o caractere. Com o armazenamento de objetos, todo o arquivo deve ser atualizado.

Uma diferença importante entre alguns tipos de armazenamento é se eles oferecem armazenamento em nível de blocos ou armazenamento em nível de objeto. 

Essa diferença tem um grande efeito sobre throughput, latência e custo da sua solução de armazenamento. Geralmente, as soluções de armazenamento em bloco são mais rápidas e usam menos largura de banda, mas podem custar mais do que o armazenamento no nível do objeto.

<img width="628" height="354" alt="Captura de tela 2026-05-06 153119" src="https://github.com/user-attachments/assets/16553417-6ef2-4e44-bb5d-094fa83eb79d" />

Os volumes do Amazon EBS baseados em SSD de IOPS provisionadas podem oferecer a melhor performance. No entanto, se o aplicativo não exigir ou não usar umo desempenho tão alta, o SSD de uso geral pode ser suficiente. Somente SSDs podem ser usados como volumes de inicialização para instâncias do EC2.

<img width="631" height="357" alt="Captura de tela 2026-05-06 153301" src="https://github.com/user-attachments/assets/0e69dad0-f129-4fe0-8776-101e20fd90cd" />


Anteriormente dito, um volume do Amazon EBS é um dispositivo de armazenamento durável em nível de blocos que você pode anexar a uma única instância do EC2. Você pode usar os volumes do Amazon EBS como armazenamento principal de dados que exigem atualizações frequentes, como o drive do sistema para uma instância ou armazenamento de uma aplicação de banco de dados.



Apresentação da Seção 3: Amazon Simple Storage Service.
//

<img width="633" height="354" alt="Captura de tela 2026-05-06 153622" src="https://github.com/user-attachments/assets/39689a8c-107e-45c9-ae8a-6d38d2c0adba" />

O Amazon S3 é um armazenamento em nível de objeto, o que significa que, se você quiser alterar uma parte de um arquivo, deverá fazer a alteração e carregar novamente o arquivo completo modificado. O Amazon S3 armazena dados como objetos dentro de recursos denominados buckets. 

<img width="636" height="359" alt="Captura de tela 2026-05-06 153735" src="https://github.com/user-attachments/assets/0b7950e4-827d-4997-b5d6-24572f73bff3" />

O Amazon S3 é uma solução gerenciada de armazenamento na nuvem, projetada para ser dimensionada continuamente e fornecer 11 noves de durabilidade. É possível armazenar praticamente quantos objetos você quiser, bem como gravar, lere excluir objetos em seu bucket. Os nomes de bucket são universai se devem ser únicos entre todos os nomes de buckets existentes no Amazon S3. Os objetos podem ter até 5 TB de tamanho. Por padrão, osdados no Amazon S3 são armazen ados com redundância em várias instalações e diversos dispositivos em cada instalação.

Osdados armazenadosno Amazon S3 não estão associadosa nenhum servidor específico, e você não precisa gerenciar nenhuma infraestrutura por conta própria. Você pode colocar quantos objetos quiserno Amazon S3. O Amazon S3 contém trilhões de objetos e atinge regularmente milhões ems olicitações por segundo. 

<img width="633" height="359" alt="Captura de tela 2026-05-06 154311" src="https://github.com/user-attachments/assets/d5286d96-6ca0-44ee-831a-9b7df0581445" />


•AmazonS3 Standard: o Amazon S3 Standard fo iprojetado para oferecer armazenamento de objetos de alta durabilidade, disponibilidade e desempenho para dados acessados com frequência. Como fornec ebaixa latência e throughput alto, o Amazon S3 Standard é adequado para uma grande variedade de casos de uso, como aplicações na nuvem, sites dinâmicos, distribuiçãode conteúdo, aplicativos móveis e de jogos e dados analíticos de big data.

•AmazonS3 Intelligent-Tiering: a classede armazenamento Amazon S3 Intelligent-Tiering foi projetada para otimizar os custos, movendo automaticamente os dados para o nível de acesso mais econômico, sem impacto no desempenho, nem despesas operacionais gerais. Por uma pequena taxa mensal de automaçãoe monitoramento por objeto, o Amazon S3 monitora os padrões de acesso dos objetosno Amazon S3 Intelligent-Tiering e move aqueles objetos que não foram acessados por 30 dias consecutivos para o nível de acesso infrequente. Se um objetono nívelde acesso infrequente for acessado, ele será automaticamente movido de volta para o nível de acesso frequente. Não há taxas de recuperação ao usar a classe de armazenamento do Amazon S3 Intelligent-Tiering e não há taxas adicionais quando os objetos são movidos entre níveis de acesso. Funciona bem para dados de longa duração com padrões de acesso desconhecidos ou imprevisíveis.


Apresentação da Seção 4: Amazon S3 Glacier
//

<img width="634" height="357" alt="Captura de tela 2026-05-06 155415" src="https://github.com/user-attachments/assets/7ecf0d61-12cf-48c1-be5f-9d3a94ca434a" />

Ao usar o Amazon S3 Glacier para arquivar dados, você pode armazenar seus dados a um custo extremamente baixo (mesmo em comparação ao Amazon S3), mas não pode recuperar seus dados imediatamente quando desejar. 

•Arquivo: qualquerobjeto(comofoto, vídeo, arquivooudocumento) armazenadono Amazon S3 Glacier. É a unidade básica de armazenamento no Amazon S3 Glacier. Cada arquivo tem seu próprio ID exclusivo e também pode ter uma descrição.

•Cofre: um contêiner para armazenar arquivos. Ao criar um cofre, você especifica o nome do cofree a Região onde deseja localizar o cofre.

•Política de acesso ao cofre: determine quem pode e não pode acessar os dados armazenados no cofree quais operações os usuários podem e não podem executar. Uma política de permissões de acesso ao cofre pode ser criada para cada cofre para gerenciar permissões de acesso para um cofre específico. Você também pode usar uma política de bloqueio de cofre para garantir que um cofre não possa ser alterado. Cada cofre pode ter uma política de acesso ao cofree uma política de bloqueio de cofre associada a ele.

////

Laboratório 4: Como trabalhar com o EBS
Visão geral do laboratório
diagrama de arquitetura

O foco deste laboratório é o Amazon Elastic Block Store (Amazon EBS), um importante mecanismo de armazenamento subjacente para instâncias do Amazon EC2. Neste laboratório, você aprenderá a criar um volume do Amazon EBS, associá-lo a uma instância, aplicar um sistema de arquivos ao volume e fazer um backup de snapshot.

 

Tópicos abordados
Ao final deste laboratório, você será capaz de:

Criar um volume do Amazon EBS
Associar e montar o volume em uma instância do EC2
Criar um snapshot do volume
Criar um novo volume com base no seu snapshot
Associar e montar o novo volume em sua instância do EC2
 

Duração
Este laboratório levará aproximadamente 30 minutos para ser concluído.

 

Restrições de serviço da AWS
Neste ambiente de laboratório, o acesso aos serviços e às ações de serviços da AWS pode ser restrito aos necessários para concluir as instruções do laboratório. Você poderá encontrar erros se tentar acessar outros serviços ou executar ações além das descritas neste laboratório.

 

O que é Amazon Elastic Block Store?
O Amazon Elastic Block Store (Amazon EBS) oferece armazenamento persistente para instâncias do Amazon EC2. Os volumes do Amazon EBS são vinculados à rede e persistem de maneira independente à vida útil de uma instância. Os volumes do Amazon EBS são volumes altamente disponíveis e extremamente confiáveis que podem ser aproveitados como uma partição de inicialização das instâncias do Amazon EC2 ou associados a uma instância em execução do Amazon EC2 como um dispositivo de blocos padrão.

Quando utilizadas como uma partição de inicialização, as instâncias do Amazon EC2 podem ser interrompidas e posteriormente reiniciadas, permitindo que você pague somente pelos recursos de armazenamento utilizados, mantendo o estado de sua instância. Os volumes do Amazon EBS oferecem melhor durabilidade em comparação aos armazenamentos locais de instâncias do Amazon EC2, porque os volumes do Amazon EBS são automaticamente replicados no back-end (em uma única zona de disponibilidade).

Para aqueles que desejam ainda maior durabilidade, o Amazon EBS fornece a capacidade de criar snapshots de momentos específicos de seus volumes, sendo armazenados no Amazon Simple Storage Service (Amazon S3) e automaticamente duplicados pelas várias zonas de disponibilidade. Esses snapshots podem ser usados como ponto inicial para novos volumes do Amazon EBS e podem proteger seus dados para uma durabilidade a longo prazo. Você pode também, facilmente, compartilhar esses snapshots com os colegas de trabalho e com outros desenvolvedores da AWS.

Este guia de laboratório explica os conceitos básicos do Amazon EBS detalhadamente. No entanto, ele pode incluir apenas uma breve visão geral dos conceitos do Amazon EBS. Para obter mais informações, consulte a documentação do Amazon EBS.

 

Recursos de volume Amazon EBS
Os volumes do Amazon EBS contam com os seguintes recursos:

Armazenamento persistente: a vida útil do volume independe de qualquer instância específica do Amazon EC2.

Uso geral: os volumes do Amazon EBS são dispositivos de blocos brutos e não formatados que podem ser usados em qualquer sistema operacional.

Alto desempenho: os volumes do Amazon EBS são iguais ou melhores que as unidades locais do Amazon EC2.

Alta confiabilidade: os volumes do Amazon EBS têm redundância integrada em uma zona de disponibilidade.

Projetado para resiliência: a AFR (taxa anual de falhas) do Amazon EBS está entre 0,1% e 1%.

Tamanho variável: os tamanhos de volume variam de 1 GB a 16 TB.

Fácil de usar: os volumes do Amazon EBS podem ser facilmente criados, anexados, incluídos em backup, restaurados e excluídos.

 

Acessar o Console de Gerenciamento da AWS
No topo destas instruções, escolha  Iniciar laboratório.

A sessão de laboratório será iniciada.

Um cronômetro ficará visível no topo da página e mostrará o tempo restante da sessão.

 Dica: para atualizar a duração da sessão a qualquer momento, selecione  Iniciar laboratório novamente antes que o cronômetro seja zerado.

Antes de continuar, aguarde até o ícone circular à direita do link da AWS  no canto superior esquerdo ficar verde. 

 

Para se conectar ao Console de Gerenciamento da AWS, escolha o link da AWS no canto superior esquerdo.

Uma nova guia do navegador será aberta, e você acessará o console.

 Dica: se uma nova guia não for aberta, você verá um banner ou um ícone no topo do navegador com uma mensagem informando que o programa está impedindo que o site abra janelas pop-up. Selecione o banner ou ícone e escolha Permitir pop-ups.

 

Organize a guia do Console de Gerenciamento da AWS para que ela seja exibida com essas instruções. O ideal seria você poder visualizar as duas guias do navegador ao mesmo tempo para facilitar o acompanhamento das etapas do laboratório.

 

Como obter crédito para seu trabalho
Ao final deste laboratório, você receberá instruções de como enviar o laboratório para receber uma pontuação com base em seu progresso.

 Dica: o script que verifica seu trabalho só pode conceder pontos se você nomear recursos e definir as configurações conforme especificado. Em particular, os valores nessas instruções que aparecem This Format devem ser inseridos exatamente como documentado (diferenciando letras maiúsculas de minúsculas).

 

Tarefa 1: Criar um novo volume do EBS
Nesta tarefa, você criará e associará um volume do Amazon EBS a uma nova instância do Amazon EC2.

No Console de Gerenciamento da AWS, na caixa de pesquisa ao lado de  Serviços , pesquise e escolha EC2.

 

No painel de navegação à esquerda, selecione Instâncias.

Uma instância do Amazon EC2 chamada Lab já foi iniciada para o laboratório.

 

Observe a Zona de Disponibilidade da instância. Ela será semelhante a us-west-1a.

 

No painel de navegação à esquerda, selecione Volumes.

Você verá um volume existente que a instância do Amazon EC2 está usando. Esse volume tem um tamanho de 8 GiB, o que facilita a distinção do volume que você criará em seguida, que será de 1 GiB.

 

Selecione Criar volume e configure:

Tipo de volume: SSD de uso geral (gp2)

Tamanho (GiB): 1. OBSERVAÇÃO: você pode estar impedido de criar volumes grandes.

Zona de Disponibilidade: selecione a mesma Zona de Disponibilidade da instância do EC2.

Escolha Adicionar tag.

No Editor de tag, insira:

Chave: Name

Valor: My Volume

 

Selecione Criar volume.

O novo volume aparecerá na lista e o estado dele mudará de Criando para Disponível. Talvez seja necessário atualizar  para ver o novo volume.

 

Tarefa 2: Associar o volume a uma instância
Nesta tarefa, você anexará o novo volume do EBS à instância do Amazon EC2.

Selecione  Minha AMI.

 

No menu Ações, escolha Anexar volume.

 

Selecione o campo Instância e escolha a instância Lab.

Observe que o nome do Dispositivo está definido como /dev/sdf. Observe também a mensagem exibida que “Os kernels Linux mais recentes podem renomear seus dispositivos para /dev/xvdf até /dev/xvdp internamente, mesmo quando o nome do dispositivo inserido aqui (e mostrado nos detalhes) for /dev/sdf até /dev/sdp”.

 

Escolha Associar volume.

O estado do volume agora é Em uso.

 

Tarefa 3: Conectar-se à sua instância do Amazon EC2
Nesta tarefa, você se conectará à instância do EC2 usando o EC2 Instance Connect, que concede acesso a um terminal no navegador.

No Console de Gerenciamento da AWS, na caixa de pesquisa ao lado de  Serviços , pesquise e escolha EC2.

 

Selecione Instâncias.

 

Selecione a instância Lab e escolha Conectar.

 

Na guia EC2 Instance Connect, escolha Conectar. 

Uma sessão do terminal do EC2 Instance Connect é aberta e exibe uma solicitação $. 

 

Tarefa 4: Criar e configurar o seu sistema de arquivos
Nesta tarefa, você adicionará o novo volume a uma instância do Linux como um sistema de arquivos ext3 no ponto de montagem /mnt/data-store.

Visualize o armazenamento disponível em sua instância:

Execute o seguinte comando:

<img width="1112" height="38" alt="Captura de tela 2026-05-06 160400" src="https://github.com/user-attachments/assets/d8a7a2d9-1311-4635-8fd4-f8e8d4267d7a" />


Você deve ver um resultado semelhante a este:


<img width="1112" height="178" alt="Captura de tela 2026-05-06 160405" src="https://github.com/user-attachments/assets/368da938-280e-4826-a144-a6e9d12fb5bc" />


A saída mostra que o volume de disco original de 8 GB /dev/xvda1 foi montado em /, o que indica que é o volume raiz. Ele hospeda o sistema operacional da instância do EC2. 

O outro volume de 1 GB que você anexou à instância Lab não está listado, pois você ainda não criou um sistema de arquivos nele nem montou o disco. Essas ações são necessárias para que o sistema operacional Linux possa usar o novo espaço de armazenamento. Você fará essas ações em seguida.

 

Crie um sistema de arquivos ext3 no novo volume:


<img width="1115" height="27" alt="Captura de tela 2026-05-06 160414" src="https://github.com/user-attachments/assets/c0f7116c-73e3-4c9d-a831-d04b2dbd0973" />


A saída deve indicar que um novo sistema de arquivos foi criado no volume anexado.

 

Crie um diretório para montar o novo volume de armazenamento:

<img width="1115" height="35" alt="Captura de tela 2026-05-06 160420" src="https://github.com/user-attachments/assets/673eb963-c419-4fb0-9874-1436fb0bf760" />

 

Monte o novo volume:


<img width="1108" height="40" alt="Captura de tela 2026-05-06 160425" src="https://github.com/user-attachments/assets/8775d0e9-a669-4667-a92c-f50e652cc9c5" />


Para configurar a instância do Linux para montar esse volume sempre que a instância for iniciada, você precisará adicionar uma linha a /etc/fstab. Execute o comando abaixo para realizar isso:

<img width="1108" height="31" alt="Captura de tela 2026-05-06 160430" src="https://github.com/user-attachments/assets/0f79d8d0-a692-487e-ac67-dd6b2131078f" />

 

Visualize o arquivo de configuração para verificar a configuração na última linha:

<img width="1117" height="43" alt="Captura de tela 2026-05-06 160435" src="https://github.com/user-attachments/assets/f9b30b4d-e8e0-477d-a0b9-0ccf2198f77a" />

 

Visualize o armazenamento disponível novamente:

<img width="1123" height="45" alt="Captura de tela 2026-05-06 160439" src="https://github.com/user-attachments/assets/c12b94c8-00f1-4fa8-af11-e69042c8a217" />

O resultado será semelhante ao mostrado a seguir.
<img width="1113" height="231" alt="Captura de tela 2026-05-06 160445" src="https://github.com/user-attachments/assets/a0e27d87-483d-4d13-b499-3b55489287d6" />

 

No volume montado, crie um arquivo e adicione um texto a ele.

<img width="1136" height="49" alt="Captura de tela 2026-05-06 160450" src="https://github.com/user-attachments/assets/90fa7bf0-773e-463f-a522-155d5e0e925a" />

 

Verifique que o texto foi gravado no seu volume.

<img width="1118" height="42" alt="Captura de tela 2026-05-06 160454" src="https://github.com/user-attachments/assets/281505d0-5f03-4e08-8979-680f3de32741" />

		Deixe a sessão do EC2 Instance Connect em execução. Você retornará a ela mais tarde neste laboratório.

 

Tarefa 5: Criar um snapshot do Amazon EBS
Nesta tarefa, você criará um snapshot do seu volume do EBS.

Você pode criar qualquer número de snapshots pontuais e consistentes dos volumes do Amazon EBS a qualquer momento. Os snapshots do Amazon EBS são armazenados no Amazon S3 com alta durabilidade. Novos volumes do Amazon EBS podem ser criados com base em snapshots para clonagem ou restauração de backups. Os snapshots do Amazon EBS também podem ser facilmente compartilhados entre usuários da AWS ou copiados para Regiões AWS.

No console do EC2, selecione Volumes e  Meu volume.

 

No menu Ações, selecione Criar snapshot.

 

Escolha Adicionar tag e configure:

Chave: Name
Valor: My Snapshot
Selecione Criar snapshot.
 

No painel de navegação à esquerda, selecione Snapshots.

Seu snapshot será exibido. O status começará com um estado Pendente, o que significa que o snapshot está sendo criado. Depois, ele será alterado para o estado Concluído. 

Observação: somente os blocos de armazenamento usados são copiados para os snapshots, portanto, os blocos vazios não ocupam espaço de armazenamento do snapshot.

 

Na sessão do EC2 Instance Connect, exclua o arquivo que você criou no volume.
<img width="1132" height="49" alt="Captura de tela 2026-05-06 160500" src="https://github.com/user-attachments/assets/cf89470d-60d2-4736-a51e-5de2d29af3c8" />

 

Verifique se o arquivo foi excluído.

<img width="1125" height="57" alt="Captura de tela 2026-05-06 160505" src="https://github.com/user-attachments/assets/34294e66-637e-431a-afe8-e6e1b4f5057f" />

O arquivo foi excluído.

 

Tarefa 6: Restaurar o snapshot do Amazon EBS
Se você quiser recuperar os dados armazenados em um snapshot, poderá Restaurar o snapshot em um novo volume do EBS.

 

Criar um volume por meio do seu snapshot
No console do EC2, selecione  Meu snapshot.

 

No menu Ações, selecione Create volume from snapshot (Criar volume do snapshot).

 

Em Zona de Disponibilidade, selecione a mesma Zona de Disponibilidade usada anteriormente.

 

Escolha Adicionar tag e configure:

Chave: Name
Valor: Restored Volume
Selecione Criar volume.
Observação: ao restaurar um snapshot para um novo volume, você também pode modificar a configuração, como alterar o tipo de volume, o tamanho ou a Zona de Disponibilidade.

 

Anexar o volume restaurado à sua instância do EC2
No painel de navegação à esquerda, selecione Volumes.

 

Selecione  Restored Volume (Volume restaurado).

 

No menu Ações, escolha Associar volume.

 

Selecione o campo Instância e escolha a instância exibida Lab.

Observe que o campo Dispositivo está definido como /dev/sdg. Você usará esse identificador de dispositivo em uma tarefa posterior.

 

Escolha Associar volume.

O estado do volume agora é Em uso.

 

Montar o volume restaurado
Crie um diretório para montar o novo volume de armazenamento:

<img width="1121" height="43" alt="Captura de tela 2026-05-06 160514" src="https://github.com/user-attachments/assets/933601f8-c668-49dd-93b0-7fa09fd2714b" />

 

Monte o novo volume:

<img width="1130" height="61" alt="Captura de tela 2026-05-06 160518" src="https://github.com/user-attachments/assets/009f0967-6f60-47ce-9276-0da248f4edcd" />

 

Verifique se o volume montado tem o arquivo que você criou anteriormente.

<img width="1134" height="33" alt="Captura de tela 2026-05-06 160522" src="https://github.com/user-attachments/assets/f6f42128-b99d-44fe-aee6-74f9bcd2a42e" />

Você deverá ver um arquivo .txt.

 

Envio do trabalho
Para registrar seu progresso, selecione Enviar no topo destas instruções.

 

Quando solicitado, selecione Sim.

Depois de alguns minutos, o painel de notas é exibido e mostra quantos pontos você obteve em cada tarefa. Se os resultados não forem exibidos após alguns minutos, selecione Notas no topo destas instruções.

 Dica: você pode enviar seu trabalho várias vezes. Depois de fazer as alterações, selecione Enviar novamente. Seu último envio é registrado para o laboratório.

 

Para ver o feedback detalhado sobre seu trabalho, selecione Relatório de envio.

 Dica: se você não tiver recebido a pontuação total em alguma verificação, poderá haver detalhes úteis no relatório de envio.

 

Conclusão
 Parabéns! Você concluiu com sucesso as tarefas:

Criou um volume do Amazon EBS

Associou o volume a uma instância do EC2

Criou um sistema de arquivos no volume

Adicionou um arquivo ao volume

Criou um snapshot do seu volume

Criou um novo volume com base no snapshot

Associou e montou o novo volume na sua instância do EC2

Verificou se o arquivo que você criou anteriormente estava no volume recém-criado

 

Laboratório concluído
Parabéns! Você concluiu o laboratório.

Selecione Encerrar laboratório no topo da página e Sim para confirmar que você deseja encerrar o laboratório.  

Um painel será exibido com a mensagem: "DELETE has been initiated... You may close this message box now." (A EXCLUSÃO foi iniciada. Você pode fechar esta caixa de mensagem agora.)

 

Selecione o X no canto superior direito para fechar o painel.
