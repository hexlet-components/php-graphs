<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-graphs">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# php-graphs

[![CI](https://github.com/hexlet-components/php-graphs/actions/workflows/phpci.yaml/badge.svg)](https://github.com/hexlet-components/php-graphs/actions/workflows/phpci.yaml)
[![Check](https://github.com/hexlet-components/php-graphs/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/php-graphs/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=php-graphs), образовательного проекта.

Functions for working with Graphs.

## Examples

```php
<?php

use function Php\Graphs\graphs\makeJoints;
use function Php\Graphs\graphs\buildTreeFromLeaf;
use function Php\Graphs\graphs\sortJoints;

$tree = ['B', [
    ['D'],
    ['A', [
        ['C', [
            ['F'],
            ['E'],
        ]],
    ]],
]];

$joints = makeJoints($tree);
$transformed = buildTreeFromLeaf($joints, 'C');
// ['C', [
//     ['F'],
//     ['E'],
//     ['A', [
//         ['B', [
//             ['D'],
//         ]],
//     ]],
// ]];

sortTree($transformed);
// ['C', [
//     ['A', [
//         ['B', [
//             ['D'],
//         ]],
//     ]],
//     ['E'],
//     ['F'],
// ]];
```
