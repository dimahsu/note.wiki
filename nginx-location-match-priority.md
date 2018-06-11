Nginx location match priority
(location =) > (location fullpath >) >(location ^~ path) >(location ~* regex) > (location path)