# change PHPDockerIO to custom build
FROM ubuntu:jammy AS cli

# Fixes some weird terminal issues such as broken clear / CTRL+L
ENV TERM=linux

# Ensure apt doesn't ask questions when installing stuff
ENV DEBIAN_FRONTEND=noninteractive

# Install Ondrej repos for Ubuntu jammy, PHP, composer and selected extensions - better selection than
# the distro's packages
ARG PHP_WORKSPACE_VERSION=8.3
# OPcache is statically built into PHP 8.5+, so the phpX.Y-opcache package exists only for < 8.5
RUN set -eux; \
    PACKAGES="ca-certificates \
    curl \
    unzip \
    php$PHP_WORKSPACE_VERSION-apcu \
    php$PHP_WORKSPACE_VERSION-cli \
    php$PHP_WORKSPACE_VERSION-curl \
    php$PHP_WORKSPACE_VERSION-dev \
    php$PHP_WORKSPACE_VERSION-gd \
    php$PHP_WORKSPACE_VERSION-imagick \
    php$PHP_WORKSPACE_VERSION-intl \
    php$PHP_WORKSPACE_VERSION-interbase \
    php$PHP_WORKSPACE_VERSION-mbstring \
    php$PHP_WORKSPACE_VERSION-mcrypt \
    php$PHP_WORKSPACE_VERSION-memcache \
    php$PHP_WORKSPACE_VERSION-memcached \
    php$PHP_WORKSPACE_VERSION-mysql \
    php$PHP_WORKSPACE_VERSION-readline \
    php$PHP_WORKSPACE_VERSION-soap \
    php$PHP_WORKSPACE_VERSION-tokenizer \
    php$PHP_WORKSPACE_VERSION-xml \
    php$PHP_WORKSPACE_VERSION-zip \
    git \
    iputils-ping \
    libatomic1 \
    mc \
    nano \
    openssh-client \
    vim \
    zsh"; \
    if dpkg --compare-versions "$PHP_WORKSPACE_VERSION" lt 8.5; then \
        PACKAGES="$PACKAGES php$PHP_WORKSPACE_VERSION-opcache"; \
    fi; \
    apt-get update \
    && apt-get install -y --no-install-recommends gnupg \
    && echo "deb http://ppa.launchpad.net/ondrej/php/ubuntu jammy main" > /etc/apt/sources.list.d/ondrej-php.list \
    && apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 4F4EA0AAE5267A6C \
    && apt-get update \
    && apt-get -y --no-install-recommends install $PACKAGES \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /usr/share/doc/* ~/.composer

COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

RUN id ubuntu >/dev/null 2>&1 && userdel -r ubuntu || true
RUN usermod -u 1000 www-data && groupmod -g 1000 www-data

WORKDIR "/var/www/bitrix"

# necessary for vscode-server and agent configs (must be writable by www-data)
RUN mkdir -p /var/www/.vscode-server /var/www/.config/opencode /var/www/.local /var/www/.pi/agent \
    && chown -R www-data:www-data /var/www

# install phpmd php-cs-fixer phpcbf
RUN curl -L https://cs.symfony.com/download/php-cs-fixer-v3.phar -o /usr/bin/php-cs-fixer && \
    chmod +x /usr/bin/php-cs-fixer && \
    curl -L https://phpmd.org/static/latest/phpmd.phar -o /usr/bin/phpmd && \
    chmod +x /usr/bin/phpmd && \
    curl -L https://phars.phpcodesniffer.com/phpcs.phar -o /usr/bin/phpcs && \
    chmod +x /usr/bin/phpcs && \
    curl -L https://phars.phpcodesniffer.com/phpcbf.phar -o /usr/bin/phpcbf && \
    chmod +x /usr/bin/phpcbf

# install nodejs
USER www-data
ARG NODE_VERSION=26.13.0
ENV NVM_DIR /var/www/.nvm
RUN mkdir -p /var/www/.nvm && touch /var/www/.bashrc
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash && \
    bash -c "source $NVM_DIR/nvm.sh && nvm install ${NODE_VERSION} && nvm alias default $NODE_VERSION && \
    nvm use default"
ENV NODE_PATH $NVM_DIR/v$NODE_VERSION/lib/node_modules
ENV PATH $NVM_DIR/versions/node/v$NODE_VERSION/bin:$PATH

# install nodejs tools
RUN npm install --global yarn pnpm@latest @bitrix/chef

# install zsh
RUN sh -c "$(curl -L https://github.com/deluan/zsh-in-docker/releases/download/v1.2.1/zsh-in-docker.sh)" -- \
    -t robbyrussell \
    -p git \
    -p https://github.com/marlonrichert/zsh-autocomplete \
    -p https://github.com/zsh-users/zsh-autosuggestions \
    -p https://github.com/lukechilds/zsh-nvm \
    -x
RUN sed -i "s/export LANG='en_US.UTF-8'/export LANG='C.UTF-8'/g" ~/.zshrc && \
    sed -i "s/export LANGUAGE='en_US:en'//g" ~/.zshrc && \
    sed -i "s/export LC_ALL='en_US.UTF-8'//g" ~/.zshrc

# Register autocomplete functions
RUN sed -i \
    -e '/^plugins=/s/ zsh-autocomplete//' \
    -e '/^source .*oh-my-zsh.sh/i source "$ZSH/custom/plugins/zsh-autocomplete/zsh-autocomplete.plugin.zsh"' \
    /var/www/.zshrc \
    && printf '%s\n' 'skip_global_compinit=1' >> /var/www/.zshenv

# install opencode (optionally)
# RUN curl -fsSL https://opencode.ai/v2/install | bash
# USER root
# RUN ln -s /var/www/.opencode/bin/opencode /usr/bin/opencode
# USER www-data
# COPY --chown=www-data:www-data ./opencode.json /var/www/.config/opencode/opencode.json
# COPY --chown=www-data:www-data ./cli.json /var/www/.config/opencode/cli.json

# install pi agent (optionally)
# RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent
# COPY --chown=www-data:www-data ./models.json /var/www/.pi/agent/models.json
# COPY --chown=www-data:www-data ./settings.json /var/www/.pi/agent/settings.json

# anything created as root above must stay writable by www-data
# RUN chown -R www-data:www-data /var/www/.config /var/www/.local /var/www/.pi

COPY ./php.ini /etc/php/$PHP_WORKSPACE_VERSION/cli/conf.d/90-custom.ini

# necessary for vscode-server
ENV SHELL /usr/bin/zsh

CMD ["php", "-a"]

LABEL org.opencontainers.image.source="https://github.com/bitrixdock/bitrixdock"
