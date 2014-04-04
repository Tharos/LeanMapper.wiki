# Integrace Lean Mapperu do aplikace

## Vytvoření připojení

Vytvoříme si objekt [`LeanMapper\Connection`](https://github.com/Tharos/LeanMapper/blob/develop/LeanMapper/Connection.php) a předáme mu parametry potřebné pro připojení k databázi.

``` php
$connection = new LeanMapper\Connection(array(
	'driver'   => 'mysqli',
    'host'     => 'localhost',
    'username' => 'root',
    'password' => '***',
    'database' => 'mydatabase',
));
```

**Tip:** `LeanMapper\Connection` přebírá stejné parametry jako třída [`DibiConnection`](http://api.dibiphp.com/2.1/DibiConnection.html).


## Mapper

Dále potřebujeme objekt implementující [`LeanMapper\IMapper`](https://github.com/Tharos/LeanMapper/blob/develop/LeanMapper/IMapper.php). Lean Mapper nám poskytuje výchozí implementaci formou třídy [`LeanMapper\DefaultMapper`](https://github.com/Tharos/LeanMapper/blob/develop/LeanMapper/DefaultMapper.php).

``` php
$mapper = new LeanMapper\DefaultMapper;
```


## Entity factory

A jako poslední věc vytvoříme objekt, který implementuje rozhraní [`LeanMapper\IEntityFactory`](https://github.com/Tharos/LeanMapper/blob/develop/LeanMapper/IEntityFactory.php). Lean Mapper nám opět podává pomocnou ruku prostřednictvím třídy [`LeanMapper\DefaultEntityFactory`](https://github.com/Tharos/LeanMapper/blob/develop/LeanMapper/DefaultEntityFactory.php).

``` php
$entityFactory = new LeanMapper\DefaultEntityFactory;
```


## Repositáře

Abychom mohli pracovat s [entitami](entity), potřebujeme k tomu [repositáře](repositare). Předpokládejme, že máme repositář napsaný, nyní ho jen vytvoříme a předáme mu potřebné závislosti.

``` php
$bookRepository = new Model\BookRepository($connection, $mapper, $entityFactory);
```

A to je vše.


## Integrace do Nette aplikace

Ještě si ukážeme, jak použít Lean Mapper v rámci aplikace napsané v [Nette](http://nette.org). Do konfiguračního souboru aplikace (`config.neon`) si přídáme následující parametry a definice služeb:

``` yaml
parameters:
	# údaje pro připojení k DB
	leanmapper:
		driver: mysqli
		host: localhost
		username: ...
		password: ...
		database: mydatabase

# ...

services:
	# registrace Lean Mapperu
	- LeanMapper\Connection(%leanmapper%);
	- LeanMapper\DefaultMapper
	- LeanMapper\DefaultEntityFactory

	# registrace repositářů
	- Model\BookRepository
	- Model\AuthorRepository
	- ...

	# ...
```

Repositářům nemusíme ručně předávat závislosti, o to se automaticky postará [auto-wiring](http://doc.nette.org/cs/2.1/configuring#toc-auto-wiring) v Nette.


### Předání repositáře do presenteru

Pro předání repositáře do presenteru můžeme využít anotaci `@inject`.

``` php
class BookPresenter extends BasePresenter {
	/** @var \Model\BookRepository @inject */
	public $bookRepository;

	...
}
```

V rámci presenteru pak máme repositář přístupný přes `$this->bookRepository`.

**Tip:** pokud nechcete, nebo nemůžete použít anotaci `@inject`, lze pro předání repositáře použít [`inject*()` metodu](http://pla.nette.org/cs/inject-autowire).


