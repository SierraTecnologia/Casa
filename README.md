# SierraTecnologia Casa

**SierraTecnologia Casa** - Pacote Laravel completo para gerenciamento financeiro pessoal, calendário, eventos e controle doméstico.

[![Packagist](https://img.shields.io/packagist/v/sierratecnologia/casa.svg?label=Packagist&style=flat-square)](https://packagist.org/packages/sierratecnologia/casa)
[![Scrutinizer Code Quality](https://img.shields.io/scrutinizer/g/sierratecnologia/casa.svg?label=Scrutinizer&style=flat-square)](https://scrutinizer-ci.com/g/sierratecnologia/casa/)
[![Travis](https://img.shields.io/travis/sierratecnologia/casa.svg?label=TravisCI&style=flat-square)](https://travis-ci.org/sierratecnologia/casa)
[![StyleCI](https://styleci.io/repos/60968880/shield)](https://styleci.io/repos/60968880)
[![License](https://img.shields.io/packagist/l/sierratecnologia/casa.svg?label=License&style=flat-square)](https://github.com/sierratecnologia/casa/blob/master/LICENSE)
[![PHP Version](https://img.shields.io/packagist/php-v/sierratecnologia/casa.svg?style=flat-square)](https://packagist.org/packages/sierratecnologia/casa)
[![GitHub Actions](https://img.shields.io/github/actions/workflow/status/sierratecnologia/casa/ci.yml?branch=master&label=CI&style=flat-square)](https://github.com/sierratecnologia/casa/actions)


---

## Sumario

- [Introducao](#introducao)
- [Instalacao](#instalacao)
- [Arquitetura e Estrutura Interna](#arquitetura-e-estrutura-interna)
- [Principais Componentes e Responsabilidades](#principais-componentes-e-responsabilidades)
- [Uso Pratico](#uso-pratico)
- [Integracao com o Ecossistema SierraTecnologia](#integracao-com-o-ecossistema-sierratecnologia)
- [Extensao e Customizacao](#extensao-e-customizacao)
- [Exemplos Reais](#exemplos-reais)
- [Guia de Contribuicao](#guia-de-contribuicao)
- [Ferramentas de Qualidade](#ferramentas-de-qualidade)

---

## Introducao

### O que e a biblioteca Casa

**Casa** e um pacote Laravel desenvolvido pela SierraTecnologia que oferece uma solucao completa para gerenciamento financeiro pessoal e domestico. A biblioteca disponibiliza funcionalidades para controle de despesas, receitas, saldos, eventos de calendario, tarefas, rotinas e historico de atividades.

### Objetivo e Filosofia do Projeto

O objetivo principal do Casa e fornecer uma base solida e padronizada para aplicacoes que necessitam de:

- **Controle financeiro pessoal**: Gerenciamento de gastos, rendas, saldos e propostas
- **Gestao de calendario e eventos**: Agendamento, tarefas e acoes humanas
- **Planejamento economico**: Rotinas, estimativas e trabalhadores economicos
- **Rastreamento historico**: Timeline, localizacao e auditoria de atividades

A filosofia do projeto segue os principios da SierraTecnologia de **modularidade**, **reutilizacao** e **integracao** com outros pacotes do ecossistema.

### Beneficios de Uso

- **Arquitetura bem definida**: Separacao clara entre Models, Controllers, Services e Repositories
- **Integracao Laravel nativa**: Service Provider, Facades, Migrations e Views prontas
- **Controle de acesso granular**: Sistema de niveis de acesso (Public, User, Admin, Root)
- **Extensibilidade**: Facil adicao de novos modulos e funcionalidades
- **Padronizacao**: Segue os padroes da SierraTecnologia para consistencia entre projetos

### Encaixe no Ecossistema SierraTecnologia

Casa se integra nativamente com outros pacotes:

- **Transmissor**: Comunicacao e roteamento
- **Population**: Gestao de dados populacionais
- **Telefonica**: Comunicacao telefonica
- **Bancario**: Operacoes bancarias
- **Payment-Laravel**: Processamento de pagamentos

---

## Instalacao

### Requisitos Minimos

- **PHP**: ^7.2 | ^8.0
- **Laravel**: 7.x, 8.x, 9.x ou 10.x
- **Composer**: 2.x

### Extensoes PHP Necessarias

```
dom, curl, libxml, mbstring, zip, pcntl, pdo, sqlite, pdo_sqlite, bcmath, soap, intl, gd, exif, iconv
```

### Instalacao via Composer

```bash
composer require sierratecnologia/casa
```

### Publicacao de Configuracoes

```bash
# Publicar todas as configuracoes
php artisan vendor:publish --tag=sitec-config

# Publicar apenas configuracoes do Casa
php artisan vendor:publish --provider="Casa\CasaProvider" --tag=config

# Publicar views
php artisan vendor:publish --provider="Casa\CasaProvider" --tag=views

# Publicar traducoes
php artisan vendor:publish --provider="Casa\CasaProvider" --tag=translations
```

### Registro do Service Provider

O pacote utiliza auto-discovery do Laravel. Caso necessario, registre manualmente no `config/app.php`:

```php
'providers' => [
    // ...
    Casa\CasaProvider::class,
],

'aliases' => [
    // ...
    'Casa' => Casa\Facades\Casa::class,
],
```

### Execucao das Migrations

```bash
php artisan migrate
```

---

## Arquitetura e Estrutura Interna

### Estrutura de Diretorios

```
Casa/
├── bin/                          # Executaveis CLI
│   └── casa-sincronizador        # Script de sincronizacao
├── database/
│   └── migrations/               # Migrations do banco de dados
├── publishes/
│   └── config/                   # Configuracoes publicaveis
├── resources/
│   ├── assets/                   # Assets (CSS, JS)
│   └── views/                    # Views Blade
├── routes/
│   ├── web.php                   # Rotas principais
│   ├── painel/                   # Rotas do painel
│   └── rica/                     # Rotas RiCa (calendar, economic)
├── src/
│   ├── Casa.php                  # Classe principal
│   ├── CasaProvider.php          # Service Provider
│   ├── Facades/                  # Facades
│   ├── Http/
│   │   ├── Controllers/          # Controllers organizados por dominio
│   │   ├── Middleware/           # Middlewares
│   │   ├── Policies/             # Policies de autorizacao
│   │   ├── Requests/             # Form Requests para validacao
│   │   └── Resources/            # API Resources
│   ├── Models/                   # Eloquent Models
│   ├── Pipelines/                # Pipelines de processamento
│   ├── Repositories/             # Repositorios de dados
│   └── Services/                 # Servicos de negocios
└── tests/                        # Testes automatizados
```

### Organizacao dos Models

```
Models/
├── Calendar/           # Modelos de calendario
│   ├── AcaoHumana     # Acoes/atividades humanas
│   ├── Estimate       # Estimativas
│   ├── Event          # Eventos
│   └── Task           # Tarefas
├── Economic/           # Modelos economicos
│   ├── Gasto          # Despesas
│   ├── Renda          # Receitas
│   ├── Routine        # Rotinas
│   └── Worker         # Trabalhadores economicos
├── Governanca/         # Modelos de governanca
│   ├── Rotulo         # Etiquetas/Tags
│   └── WikiCategory   # Categorias Wiki
├── Historic/           # Modelos historicos
│   ├── Localization   # Historico de localizacao
│   ├── Saldo          # Saldos
│   └── Timeline       # Linha do tempo
├── Registers/          # Registros
│   └── Spent          # Gastos registrados
└── Vendas/             # Vendas
    └── Proposta       # Propostas comerciais
```

### Organizacao dos Controllers

```
Controllers/
├── Admin/              # Administracao
├── Comercial/          # Comercial (Clients, Projects)
├── Painel/             # Painel (Timeline, Localization)
├── RiCa/               # RiCa - Controle Financeiro
│   ├── AcaoHumanaController
│   ├── EstimateController
│   ├── EventController
│   ├── GastoController
│   ├── PropostaController
│   ├── RendaController
│   ├── RoutineController
│   ├── SaldoController
│   ├── SpentController
│   ├── TaskController
│   └── WorkerController
└── Social/             # Social (Person, Photo)
```

### Padroes Arquiteturais Adotados

1. **Service Provider Pattern**: Centralizacao do bootstrap no `CasaProvider`
2. **Repository Pattern**: Abstracao do acesso a dados (ex: `EventRepository`)
3. **Service Layer**: Logica de negocios em classes Service (ex: `CasaService`, `EventService`)
4. **Facade Pattern**: Acesso simplificado via `Casa::method()`
5. **Form Request Validation**: Validacao de entrada nos Requests
6. **API Resources**: Transformacao de dados para APIs

---

## Principais Componentes e Responsabilidades

### CasaProvider

O Service Provider principal que registra todos os componentes:

```php
<?php

namespace Casa;

use Casa\Services\CasaService;

class CasaProvider extends ServiceProvider
{
    public $packageName = 'casa';

    // Providers dependentes
    public static $providers = [
        \Transmissor\TransmissorProvider::class,
        \Population\PopulationProvider::class,
        \Telefonica\TelefonicaProvider::class,
        \Bancario\BancarioProvider::class,
    ];

    public function register()
    {
        // Registra o singleton do CasaService
        $this->app->singleton(CasaService::class, function ($app) {
            return new CasaService(config('sitec.casa'));
        });

        // Registra migrations
        $this->loadMigrationsFrom(__DIR__.'/../database/migrations');
    }

    public function boot()
    {
        // Registra rotas, views, configs
        $this->registerDirectories();
        $this->routes();
    }
}
```

### CasaService

Servico principal para operacoes do Casa:

```php
<?php

namespace Casa\Services;

class CasaService
{
    protected $config;

    public function __construct(array $config)
    {
        $this->config = $config;
    }

    /**
     * Obtem o perfil da pessoa configurada
     */
    public function getPerson()
    {
        return \Telefonica\Models\Actors\Person::find(
            $this->config['person_id']
        );
    }
}
```

### EventService

Servico para gerenciamento de eventos e calendario:

```php
<?php

namespace Casa\Services;

class EventService
{
    /**
     * Gera eventos para um intervalo de datas
     */
    public function generateEvents(Carbon $startDate, Carbon $endDate)
    {
        return Event::whereBetween('start_date', [$startDate, $endDate])
            ->orderBy('start_date')
            ->get();
    }

    /**
     * Renderiza calendario HTML
     */
    public function renderCalendar(int $year, int $month)
    {
        // Logica de renderizacao do calendario
    }
}
```

### Facade Casa

Acesso simplificado aos servicos:

```php
<?php

namespace Casa\Facades;

use Illuminate\Support\Facades\Facade;

class Casa extends Facade
{
    protected static function getFacadeAccessor()
    {
        return 'casa';
    }
}

// Uso:
Casa::getPerson();
```

### Models Principais

#### Gasto (Despesas)

```php
<?php

namespace Casa\Models\Economic;

use Casa\Models\Model;

class Gasto extends Model
{
    protected $table = 'gastos';

    protected $fillable = [
        'descricao',
        'valor',
        'data',
        'categoria_id',
        'recorrente',
    ];

    protected $casts = [
        'valor' => 'decimal:2',
        'data' => 'date',
        'recorrente' => 'boolean',
    ];
}
```

#### Renda (Receitas)

```php
<?php

namespace Casa\Models\Economic;

use Casa\Models\Model;

class Renda extends Model
{
    protected $table = 'rendas';

    protected $fillable = [
        'descricao',
        'valor',
        'data',
        'fonte',
        'recorrente',
    ];
}
```

#### Event (Eventos)

```php
<?php

namespace Casa\Models\Calendar;

use Casa\Models\Model;

class Event extends Model
{
    protected $fillable = [
        'title',
        'description',
        'start_date',
        'end_date',
        'all_day',
        'color',
    ];

    protected $casts = [
        'start_date' => 'datetime',
        'end_date' => 'datetime',
        'all_day' => 'boolean',
    ];
}
```

---

## Uso Pratico

### Configuracao Inicial

Publique e configure o arquivo `config/sitec/casa.php`:

```php
<?php

return [
    'person_id' => env('CASA_PERSON_ID', 1),

    'calendar' => [
        'default_view' => 'month',
        'first_day_of_week' => 0, // Domingo
    ],

    'currency' => [
        'symbol' => 'R$',
        'decimal_separator' => ',',
        'thousands_separator' => '.',
    ],
];
```

### Registrando Despesas

```php
<?php

use Casa\Models\Economic\Gasto;

// Criar uma despesa
$gasto = Gasto::create([
    'descricao' => 'Conta de Luz',
    'valor' => 150.00,
    'data' => now(),
    'categoria_id' => 1,
    'recorrente' => true,
]);

// Listar despesas do mes
$despesasMes = Gasto::whereMonth('data', now()->month)
    ->whereYear('data', now()->year)
    ->sum('valor');
```

### Registrando Receitas

```php
<?php

use Casa\Models\Economic\Renda;

// Criar uma receita
$renda = Renda::create([
    'descricao' => 'Salario',
    'valor' => 5000.00,
    'data' => now(),
    'fonte' => 'Emprego CLT',
    'recorrente' => true,
]);

// Calcular balanco
$totalRendas = Renda::whereMonth('data', now()->month)->sum('valor');
$totalGastos = Gasto::whereMonth('data', now()->month)->sum('valor');
$balanco = $totalRendas - $totalGastos;
```

### Gerenciando Eventos de Calendario

```php
<?php

use Casa\Models\Calendar\Event;
use Casa\Services\EventService;

// Criar evento
$event = Event::create([
    'title' => 'Reuniao de Equipe',
    'description' => 'Revisao semanal do projeto',
    'start_date' => now()->addDays(1)->setHour(14),
    'end_date' => now()->addDays(1)->setHour(15),
    'all_day' => false,
    'color' => '#3788d8',
]);

// Buscar eventos da semana
$eventService = app(EventService::class);
$eventosSemanais = $eventService->generateEvents(
    now()->startOfWeek(),
    now()->endOfWeek()
);
```

### Gerenciando Tarefas

```php
<?php

use Casa\Models\Calendar\Task;

// Criar tarefa
$task = Task::create([
    'title' => 'Pagar Contas',
    'description' => 'Pagar contas do mes',
    'due_date' => now()->endOfMonth(),
    'priority' => 'high',
    'completed' => false,
]);

// Listar tarefas pendentes
$tarefasPendentes = Task::where('completed', false)
    ->orderBy('due_date')
    ->get();
```

### Rastreando Saldos

```php
<?php

use Casa\Models\Historic\Saldo;

// Registrar saldo
$saldo = Saldo::create([
    'conta' => 'Conta Corrente',
    'valor' => 3500.00,
    'data' => now(),
]);

// Historico de saldos
$historicoSaldos = Saldo::where('conta', 'Conta Corrente')
    ->orderBy('data', 'desc')
    ->limit(30)
    ->get();
```

### Usando o Controller RiCa

Os controllers RiCa fornecem endpoints completos:

```php
// Rotas disponíveis (routes/rica/)

// Gastos
Route::resource('gastos', GastoController::class);

// Rendas
Route::resource('rendas', RendaController::class);

// Saldos
Route::resource('saldos', SaldoController::class);

// Eventos
Route::resource('events', EventController::class);

// Tasks
Route::resource('tasks', TaskController::class);
```

---

## Integracao com o Ecossistema SierraTecnologia

### Dependencias do Ecossistema

Casa se integra com os seguintes pacotes:

| Pacote | Funcionalidade |
|--------|----------------|
| `sierratecnologia/integrations` | Integracoes com servicos externos |
| `sierratecnologia/population` | Gestao de dados populacionais |
| `sierratecnologia/telefonica` | Modelos de Pessoa e comunicacao |
| `sierratecnologia/bancario` | Operacoes bancarias |
| `sierratecnologia/transmissor` | Comunicacao e roteamento |
| `sierratecnologia/payment-laravel` | Processamento de pagamentos |

### Integracao com Telefonica

```php
<?php

use Casa\Services\CasaService;

$casaService = app(CasaService::class);

// Obter pessoa associada ao Casa
$person = $casaService->getPerson();

// Acessar dados da pessoa
echo $person->name;
echo $person->email;
```

### Integracao com Google Calendar

Casa utiliza `spatie/laravel-google-calendar`:

```php
<?php

use Spatie\GoogleCalendar\Event as GoogleEvent;

// Sincronizar evento com Google Calendar
$googleEvent = new GoogleEvent;
$googleEvent->name = $event->title;
$googleEvent->startDateTime = $event->start_date;
$googleEvent->endDateTime = $event->end_date;
$googleEvent->save();
```

### Pipeline CI/CD Padrao

O projeto segue os padroes de CI/CD da SierraTecnologia:

1. **Testes automatizados**: PHPUnit com matriz PHP 8.0/8.1/8.2
2. **Analise estatica**: PHPStan nivel 5
3. **Estilo de codigo**: PSR-12 via PHP CS Fixer e PHPCS
4. **Seguranca**: Composer Audit
5. **Qualidade**: Scrutinizer, CodeClimate

### Versionamento Semantico

O projeto segue [SemVer](https://semver.org/):

- **MAJOR**: Mudancas incompativeis na API
- **MINOR**: Novas funcionalidades retrocompativeis
- **PATCH**: Correcoes de bugs retrocompativeis

---

## Extensao e Customizacao

### Adicionando Novo Modelo Financeiro

```php
<?php

namespace App\Models;

use Casa\Models\Model;

class Investimento extends Model
{
    protected $table = 'investimentos';

    protected $fillable = [
        'descricao',
        'valor_aplicado',
        'valor_atual',
        'tipo',
        'data_aplicacao',
        'rentabilidade',
    ];

    protected $casts = [
        'valor_aplicado' => 'decimal:2',
        'valor_atual' => 'decimal:2',
        'rentabilidade' => 'decimal:4',
        'data_aplicacao' => 'date',
    ];

    public function getRentabilidadePercentualAttribute()
    {
        if ($this->valor_aplicado == 0) return 0;
        return (($this->valor_atual - $this->valor_aplicado) / $this->valor_aplicado) * 100;
    }
}
```

### Estendendo o CasaService

```php
<?php

namespace App\Services;

use Casa\Services\CasaService as BaseCasaService;

class CasaService extends BaseCasaService
{
    public function getResumoFinanceiro()
    {
        return [
            'receitas' => Renda::whereMonth('data', now()->month)->sum('valor'),
            'despesas' => Gasto::whereMonth('data', now()->month)->sum('valor'),
            'saldo_atual' => Saldo::latest('data')->first()->valor ?? 0,
            'investimentos' => Investimento::sum('valor_atual'),
        ];
    }
}
```

### Substituindo Service via Container

```php
<?php

// Em AppServiceProvider ou provider customizado
$this->app->singleton(
    \Casa\Services\CasaService::class,
    \App\Services\CasaService::class
);
```

### Adicionando Novo Controller

```php
<?php

namespace App\Http\Controllers\Casa;

use Casa\Http\Controllers\RiCa\Controller;
use App\Models\Investimento;

class InvestimentoController extends Controller
{
    public function index()
    {
        $investimentos = Investimento::orderBy('data_aplicacao', 'desc')
            ->paginate(15);

        return view('casa.investimentos.index', compact('investimentos'));
    }

    public function store(Request $request)
    {
        $validated = $request->validate([
            'descricao' => 'required|string|max:255',
            'valor_aplicado' => 'required|numeric|min:0',
            'tipo' => 'required|string',
            'data_aplicacao' => 'required|date',
        ]);

        $investimento = Investimento::create($validated);

        return redirect()->route('investimentos.index')
            ->with('success', 'Investimento registrado com sucesso!');
    }
}
```

### Customizando Views

Publique e personalize as views:

```bash
php artisan vendor:publish --provider="Casa\CasaProvider" --tag=views
```

As views serao copiadas para `resources/views/vendor/casa/`.

### Adicionando Itens ao Menu

O Casa utiliza AdminLTE. Adicione itens ao menu via `$menuItens`:

```php
<?php

// Em seu Service Provider
use JeroenNoten\LaravelAdminLte\Events\BuildingMenu;

Event::listen(BuildingMenu::class, function (BuildingMenu $event) {
    $event->menu->add([
        'text' => 'Investimentos',
        'route' => 'investimentos.index',
        'icon' => 'fas fa-chart-line',
        'icon_color' => 'green',
    ]);
});
```

### Boas Praticas para Compatibilidade

1. **Nao modifique classes do vendor**: Use heranca ou composicao
2. **Use interfaces**: Facilita substituicao de implementacoes
3. **Documente breaking changes**: Mantenha CHANGELOG atualizado
4. **Testes de regressao**: Garanta que extensoes nao quebrem funcionalidades existentes

---

## Exemplos Reais

### Dashboard Financeiro Pessoal

```php
<?php

namespace App\Http\Controllers;

use Casa\Models\Economic\Gasto;
use Casa\Models\Economic\Renda;
use Casa\Models\Historic\Saldo;

class DashboardController extends Controller
{
    public function index()
    {
        $mes = now()->month;
        $ano = now()->year;

        // Resumo do mes
        $resumo = [
            'receitas' => Renda::whereMonth('data', $mes)
                ->whereYear('data', $ano)
                ->sum('valor'),
            'despesas' => Gasto::whereMonth('data', $mes)
                ->whereYear('data', $ano)
                ->sum('valor'),
        ];
        $resumo['balanco'] = $resumo['receitas'] - $resumo['despesas'];

        // Ultimos saldos
        $saldos = Saldo::orderBy('data', 'desc')
            ->limit(5)
            ->get();

        // Despesas por categoria
        $despesasPorCategoria = Gasto::whereMonth('data', $mes)
            ->whereYear('data', $ano)
            ->selectRaw('categoria_id, SUM(valor) as total')
            ->groupBy('categoria_id')
            ->with('categoria')
            ->get();

        // Evolucao mensal (ultimos 6 meses)
        $evolucao = collect(range(5, 0))->map(function ($i) {
            $data = now()->subMonths($i);
            return [
                'mes' => $data->format('M/Y'),
                'receitas' => Renda::whereMonth('data', $data->month)
                    ->whereYear('data', $data->year)
                    ->sum('valor'),
                'despesas' => Gasto::whereMonth('data', $data->month)
                    ->whereYear('data', $data->year)
                    ->sum('valor'),
            ];
        });

        return view('dashboard', compact('resumo', 'saldos', 'despesasPorCategoria', 'evolucao'));
    }
}
```

### Sistema de Metas Financeiras

```php
<?php

namespace App\Services;

use Casa\Models\Economic\Gasto;
use Casa\Models\Economic\Renda;

class MetasFinanceirasService
{
    /**
     * Verifica se meta de economia foi atingida
     */
    public function verificarMetaEconomia(float $metaMensal): array
    {
        $mes = now()->month;
        $ano = now()->year;

        $receitas = Renda::whereMonth('data', $mes)
            ->whereYear('data', $ano)
            ->sum('valor');

        $despesas = Gasto::whereMonth('data', $mes)
            ->whereYear('data', $ano)
            ->sum('valor');

        $economizado = $receitas - $despesas;

        return [
            'meta' => $metaMensal,
            'economizado' => $economizado,
            'atingida' => $economizado >= $metaMensal,
            'percentual' => $metaMensal > 0 ? ($economizado / $metaMensal) * 100 : 0,
            'falta' => max(0, $metaMensal - $economizado),
        ];
    }

    /**
     * Projeta economia anual baseado na media
     */
    public function projecaoAnual(): float
    {
        $mediaReceitas = Renda::whereYear('data', now()->year)
            ->avg('valor') * 12;

        $mediaGastos = Gasto::whereYear('data', now()->year)
            ->avg('valor') * 12;

        return $mediaReceitas - $mediaGastos;
    }
}
```

### Agenda com Notificacoes

```php
<?php

namespace App\Console\Commands;

use Casa\Models\Calendar\Task;
use Casa\Models\Calendar\Event;
use Illuminate\Console\Command;
use Illuminate\Support\Facades\Notification;

class EnviarLembretes extends Command
{
    protected $signature = 'casa:lembrar';
    protected $description = 'Envia lembretes de tarefas e eventos proximos';

    public function handle()
    {
        // Tarefas para hoje
        $tarefasHoje = Task::whereDate('due_date', today())
            ->where('completed', false)
            ->get();

        // Eventos nas proximas 24h
        $eventosProximos = Event::whereBetween('start_date', [
            now(),
            now()->addDay()
        ])->get();

        // Enviar notificacoes
        foreach ($tarefasHoje as $tarefa) {
            Notification::send(
                $tarefa->user,
                new TarefaVencendoNotification($tarefa)
            );
        }

        foreach ($eventosProximos as $evento) {
            Notification::send(
                $evento->user,
                new EventoProximoNotification($evento)
            );
        }

        $this->info("Enviados {$tarefasHoje->count()} lembretes de tarefas");
        $this->info("Enviados {$eventosProximos->count()} lembretes de eventos");
    }
}
```

### Antes e Depois

**Antes (sem Casa):**
```php
// Codigo espalhado, sem padronizacao
$despesas = DB::table('minhas_despesas')->get();
$receitas = DB::table('minhas_receitas')->get();
// Logica duplicada em varios lugares
// Sem validacao
// Sem historico
```

**Depois (com Casa):**
```php
// Codigo organizado e padronizado
$despesas = Gasto::with('categoria')->latest('data')->get();
$receitas = Renda::with('fonte')->latest('data')->get();
$saldo = Saldo::latest()->first();
$timeline = Timeline::forUser($user)->get();
// Validacao automatica via Form Requests
// Historico completo via Timeline
// Integracao com outros modulos
```

### Beneficios Observados

1. **Reducao de 60% no tempo de desenvolvimento** de features financeiras
2. **Padronizacao** entre diferentes projetos da empresa
3. **Manutencao simplificada** com codigo bem estruturado
4. **Integracao facilitada** com outros modulos SierraTecnologia
5. **Testes mais robustos** com base de codigo testavel

---

## Guia de Contribuicao

### Como Contribuir

1. **Fork** o repositorio
2. **Clone** seu fork: `git clone git@github.com:seu-usuario/casa.git`
3. **Crie uma branch**: `git checkout -b feature/minha-feature`
4. **Faca suas alteracoes** seguindo os padroes
5. **Execute os testes**: `composer test`
6. **Commit**: `git commit -m "feat: adiciona nova funcionalidade"`
7. **Push**: `git push origin feature/minha-feature`
8. **Abra um Pull Request**

### Padroes de Commit

Seguimos [Conventional Commits](https://www.conventionalcommits.org/):

```
<tipo>[escopo opcional]: <descricao>

[corpo opcional]

[rodape(s) opcional(is)]
```

**Tipos:**
- `feat`: Nova funcionalidade
- `fix`: Correcao de bug
- `docs`: Documentacao
- `style`: Formatacao
- `refactor`: Refatoracao
- `test`: Testes
- `chore`: Manutencao

### Convencoes de Branch

```
feature/nome-da-feature    # Novas funcionalidades
fix/descricao-do-bug       # Correcoes
docs/descricao             # Documentacao
refactor/descricao         # Refatoracao
```

### Versionamento Semantico

- **MAJOR** (x.0.0): Mudancas incompativeis
- **MINOR** (0.x.0): Novas funcionalidades compativeis
- **PATCH** (0.0.x): Correcoes de bugs

---

## Ferramentas de Qualidade

### Executando Testes Localmente

```bash
# Instalar dependencias
composer install

# Executar todos os testes
composer test

# Ou diretamente
./vendor/bin/phpunit

# Com cobertura
./vendor/bin/phpunit --coverage-html coverage/
```

### Analise Estatica com PHPStan

```bash
# Executar analise
composer analyse

# Ou diretamente
./vendor/bin/phpstan analyse src/ --memory-limit=2G

# Com nivel especifico
./vendor/bin/phpstan analyse src/ --level=5
```

### Verificacao de Estilo com PHPCS

```bash
# Verificar estilo
composer cs

# Ou diretamente
./vendor/bin/phpcs --standard=phpcs.xml src/

# Relatorio detalhado
./vendor/bin/phpcs --standard=phpcs.xml --report=full src/
```

### Correcao Automatica com PHP CS Fixer

```bash
# Corrigir estilo automaticamente
composer cs-fix

# Ou diretamente
./vendor/bin/php-cs-fixer fix --config=.php_cs

# Modo dry-run (apenas mostrar)
./vendor/bin/php-cs-fixer fix --dry-run --diff --config=.php_cs
```

### Executando Todas as Verificacoes

```bash
# Script completo de qualidade
composer quality
```

### Configuracao de Pre-commit (GrumPHP)

O projeto utiliza GrumPHP para verificacoes automaticas no commit:

```yaml
# grumphp.yml
grumphp:
  tasks:
    psalm: ~
    git_commit_message:
      matchers:
        - /([A-z]{2,5})-([0-9]*)/
    git_blacklist:
      keywords:
        - "die("
        - "var_dump("
        - "exit;"
```

### CI/CD no GitHub Actions

O workflow CI executa automaticamente:

1. **Testes**: PHPUnit com matriz PHP 8.0/8.1/8.2
2. **Qualidade**: PHPStan e PHPCS
3. **Estilo**: PHP CS Fixer
4. **Seguranca**: Composer Audit

```bash
# Ver status do CI
gh run list --workflow=ci.yml
```

---

## Changelog

Consulte o [Changelog](CHANGELOG.md) para historico completo de alteracoes.


## Suporte

Os seguintes canais de suporte estao disponiveis:

- [Chat no Slack](https://bit.ly/sierratecnologia-slack)
- [Ajuda por Email](mailto:help@sierratecnologia.com.br)
- [Siga no Twitter](https://twitter.com/sierratecnologia)


## Contributing & Protocols

Obrigado por considerar contribuir para este projeto! O guia de contribuicao pode ser encontrado em [CONTRIBUTING.md](CONTRIBUTING.md).

Relatorios de bugs, solicitacoes de recursos e pull requests sao muito bem-vindos.

- [Versionamento](CONTRIBUTING.md#versioning)
- [Pull Requests](CONTRIBUTING.md#pull-requests)
- [Padroes de Codigo](CONTRIBUTING.md#coding-standards)
- [Solicitacoes de Recursos](CONTRIBUTING.md#feature-requests)
- [Git Flow](CONTRIBUTING.md#git-flow)


## Vulnerabilidades de Seguranca

Se voce descobrir uma vulnerabilidade de seguranca neste projeto, envie um e-mail para [help@sierratecnologia.com.br](mailto:help@sierratecnologia.com.br). Todas as vulnerabilidades de seguranca serao prontamente abordadas.


## About SierraTecnologia

SierraTecnologia is a software solutions startup, specialized in integrated enterprise solutions for SMEs established in Rio de Janeiro, Brazil since June 2008. We believe that our drive The Value, The Reach, and The Impact is what differentiates us and unleash the endless possibilities of our philosophy through the power of software. We like to call it Innovation At The Speed Of Life. That's how we do our share of advancing humanity.


## License

This software is released under [The MIT License (MIT)](LICENSE).

(c) 2008-2020 SierraTecnologia, Some rights reserved.
