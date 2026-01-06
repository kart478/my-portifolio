# Makefile for Portfolio Website (Windows Compatible)
all: build

build:
	@echo "Building static portfolio site..."
	@if not exist dist mkdir dist
	@copy /Y *.html dist\ >nul 2>&1
	@xcopy /E /I /Y css dist\css >nul 2>&1
	@xcopy /E /I /Y js dist\js >nul 2>&1
	@xcopy /E /I /Y assets dist\assets >nul 2>&1
	@echo "Build complete - files ready in dist\"

clean:
	@if exist dist rmdir /S /Q dist

.PHONY: all build clean

# Alternative for systems without make
windows-build:
	@build.bat
