既然是使用技巧就不一定是官方的建议的规范，不过这些使用技巧，可以帮助你较好的部署和设置。

1. /Common/config/config.php  
Common Config 目录下，除了可以通过 C 函数来调用以外，还可以通过 define 设置自定义的常量，供全局调用。

## PHP
以下内容是 PHP 中的情况，并非是 ThinkPHP 中的内容，不过也会影响到你的使用

1. PHP 本身对 Float 数据处理不是太精确，可以考虑使用 String 来处理 Float 数据