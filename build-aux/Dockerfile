FROM fedora:latest AS base

# Install the dependencies needed to build everything
RUN dnf install -y meson gcc g++ python3-pip gobject-introspection-devel python3-devel python3-gobject git diffutils \
	appstream-devel dbus-x11 "dnf-command(builddep)" glslc cargo python3.11 python3.11-devel
RUN dnf build-dep -y gtk4 libadwaita

# Install GTK and libadwaita from source so we can test blueprint with newly landed features
COPY install_deps.sh .
RUN ./install_deps.sh

# Build wheels for pygobject and pythonfuzz. Building them as wheels here allows us to install them later
# without including a C toolchain in the final image.
RUN python3.11 -m ensurepip
RUN python3.11 -m pip wheel --wheel-dir=/opt/wheels/py3.11 pygobject

# The version on PyPI is very old and doesn't install. Use the upstream package registry instead.
RUN pip wheel --wheel-dir=/opt/wheels/current --extra-index-url https://gitlab.com/api/v4/projects/19904939/packages/pypi/simple pythonfuzz

# Clean up some unnecessary files
RUN rm -rf /opt/stage/usr/share/doc

FROM fedora:latest AS ci

# Install runtime dependencies
RUN dnf install -y gtk4 libadwaita python3 python3-pip python3-gobject git diffutils xorg-x11-server-Xvfb python3.11 \
		dbus-x11 meson \
	# Remove GTK and libadwaita themselves, but keep their dependencies
	&& rpm -e --nodeps gtk4 libadwaita \
	&& pip3 install --no-cache-dir furo mypy sphinx coverage black isort build twine \
	&& dnf clean all \
	&& rm -rf /var/cache/dnf

RUN --mount=type=bind,from=base,source=/opt/wheels,target=/opt/wheels \
	python3.11 -m ensurepip \
	&& python3.11 -m pip install --no-cache-dir --no-index --only-binary=:all: --find-links=/opt/wheels/py3.11 pygobject \
	&& python3.11 -m pip uninstall -y pip \
	&& pip3 install --no-cache-dir --no-index --find-links=/opt/wheels/current pythonfuzz

COPY --from=base /opt/stage /
