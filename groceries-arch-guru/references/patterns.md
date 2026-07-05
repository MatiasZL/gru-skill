# Code Patterns & Templates

## BLoC Pattern (complete template)

File: `presentation/bloc/<name>_bloc.dart`

```dart
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:freezed_annotation/freezed_annotation.dart';

part '<name>_bloc.freezed.dart';

// ============ EVENTS ============

@freezed
sealed class <Name>Event with _$<Name>Event {
  const factory <Name>Event.started() = _Started;
  const factory <Name>Event.refresh() = _Refresh;
  const factory <Name>Event.submit({required String data}) = _Submit;
}

// ============ STATES ============

@freezed
sealed class <Name>State with _$<Name>State {
  const factory <Name>State.initial() = _Initial;
  const factory <Name>State.loading() = _Loading;
  const factory <Name>State.loaded({
    required List<Item> items,
  }) = _Loaded;
  const factory <Name>State.error({
    required String message,
  }) = _Error;
}

// ============ BLOC ============

class <Name>Bloc extends Bloc<<Name>Event, <Name>State> {
  <Name>Bloc({
    required GetItems getItems,
    required SubmitItem submitItem,
  })  : _getItems = getItems,
        _submitItem = submitItem,
        super(const <Name>State.initial()) {
    on<_Started>(_onStarted);
    on<_Refresh>(_onRefresh);
    on<_Submit>(_onSubmit);
  }

  final GetItems _getItems;
  final SubmitItem _submitItem;

  Future<void> _onStarted(_Started event, Emitter<<Name>State> emit) async {
    emit(const <Name>State.loading());
    final result = await _getItems();
    result.fold(
      (items) => emit(<Name>State.loaded(items: items)),
      (failure) => emit(<Name>State.error(message: failure.message)),
    );
  }

  Future<void> _onRefresh(_Refresh event, Emitter<<Name>State> emit) async {
    emit(const <Name>State.loading());
    final result = await _getItems();
    result.fold(
      (items) => emit(<Name>State.loaded(items: items)),
      (failure) => emit(<Name>State.error(message: failure.message)),
    );
  }

  Future<void> _onSubmit(_Submit event, Emitter<<Name>State> emit) async {
    emit(const <Name>State.loading());
    final result = await _submitItem(event.data);
    result.fold(
      (_) => add(const <Name>Event.refresh()),
      (failure) => emit(<Name>State.error(message: failure.message)),
    );
  }
}
```

After creating, run: `dart run build_runner build --delete-conflicting-outputs`

## Page Pattern (GoRoute)

File: `presentation/pages/<name>_page.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';
import 'package:go_router/go_router.dart';

import '../bloc/<name>_bloc.dart';
import 'views/<name>_view.dart';

typedef <Name>BlocFactory = <Name>Bloc Function();

class <Name>Page extends GoRoute {
  <Name>Page({
    required <Name>BlocFactory <name>BlocFactory,
    super.name,
    super.routes,
  }) : super(
    path: fullPath,
    pageBuilder: (context, state) => CupertinoPage(
      child: BlocProvider<<Name>Bloc>.value(
        value: <name>BlocFactory(),
        child: const <Name>View(),
      ),
    ),
  );

  static const String fullPath = '/<path>';

  static void open(BuildContext context) => context.push(fullPath);
}
```

## View Pattern

File: `presentation/pages/views/<name>_view.dart`

```dart
import 'package:flutter/material.dart';
import 'package:flutter_bloc/flutter_bloc.dart';

import '../<name>_page.dart';
import '../../bloc/<name>_bloc.dart';

class <Name>View extends StatelessWidget {
  const <Name>View({super.key});

  @override
  Widget build(BuildContext context) {
    return BlocBuilder<<Name>Bloc, <Name>State>(
      builder: (context, state) {
        return state.when(
          initial: () => const SizedBox.shrink(),
          loading: () => const Center(child: CircularProgressIndicator()),
          loaded: (items) => ListView.builder(
            itemCount: items.length,
            itemBuilder: (context, index) => ListTile(
              title: Text(items[index].title),
            ),
          ),
          error: (message) => Center(child: Text(message)),
        );
      },
    );
  }
}
```

## DI Module Pattern

File: `di/dependencies.module.dart`

```dart
import 'package:get_it/get_it.dart';
import 'package:injectable/injectable.dart';

import '../data/datasources/<name>_local_datasource.dart';
import '../data/datasources/<name>_rest_datasource.dart';
import '../data/repositories/<name>_repository_data.dart';
import '../domain/repositories/<name>_repository.dart';
import '../domain/usecases/get_<name>_items.dart';
import '../domain/usecases/submit_<name>_item.dart';
import '../presentation/bloc/<name>_bloc.dart';

class <Name>PackageModule extends MicroPackageModule {
  @override
  FutureOr<void> configure(_) async {
    // Data sources
    _.addLazySingleton<<Name>LocalDataSource>(
      () => <Name>LocalDataSource(_.get<SharedPreferencesAsync>()),
    );
    _.addLazySingleton<<Name>RestDataSource>(
      () => <Name>RestDataSource(_.get<Bff<Name>Api>()),
    );

    // Repository
    _.addLazySingleton<<Name>Repository>(
      () => <Name>RepositoryData(
        localDataSource: _.get<<Name>LocalDataSource>(),
        restDataSource: _.get<<Name>RestDataSource>(),
      ),
    );

    // Use cases
    _.addLazySingleton<Get<Name>Items>(
      () => Get<Name>Items(repository: _.get<<Name>Repository>()),
    );
    _.addLazySingleton<Submit<Name>Item>(
      () => Submit<Name>Item(repository: _.get<<Name>Repository>()),
    );

    // BLoC
    _.addFactory<<Name>Bloc>(
      () => <Name>Bloc(
        getItems: _.get<Get<Name>Items>(),
        submitItem: _.get<Submit<Name>Item>(),
      ),
    );
  }
}
```

## Use Case Pattern

File: `domain/usecases/get_<name>_items.dart`

```dart
import 'package:core/core.dart';
import '../entities/<name>_item.dart';
import '../repositories/<name>_repository.dart';

class Get<Name>Items {
  Get<Name>Items({required <Name>Repository repository})
    : _repository = repository;

  final <Name>Repository _repository;

  Future<Result<List<<Name>Item>, DomainException>> call() {
    return _repository.getItems();
  }
}
```

## Repository Pattern

Interface: `domain/repositories/<name>_repository.dart`
```dart
abstract class <Name>Repository {
  Future<Result<List<<Name>Item>, DomainException>> getItems();
  Future<Result<void>, DomainException>> submitItem(String data);
}
```

Implementation: `data/repositories/<name>_repository_data.dart`
```dart
class <Name>RepositoryData implements <Name>Repository {
  <Name>RepositoryData({
    required <Name>LocalDataSource localDataSource,
    required <Name>RestDataSource restDataSource,
  }) : _local = localDataSource, _rest = restDataSource;

  final <Name>LocalDataSource _local;
  final <Name>RestDataSource _rest;

  @override
  Future<Result<List<<Name>Item>, DomainException>> getItems() async {
    try {
      final items = await _rest.getItems();
      return Ok(items);
    } on Exception catch (e) {
      return Err(UnexpectedException(e.toString()));
    }
  }

  @override
  Future<Result<void>, DomainException>> submitItem(String data) async {
    try {
      await _rest.submitItem(data);
      return const Ok(null);
    } on Exception catch (e) {
      return Err(UnexpectedException(e.toString()));
    }
  }
}
```

## Package pubspec.yaml Template

```yaml
name: <feature_name>
description: "<Feature> package"
version: 0.0.1
publish_to: 'none'

environment:
  sdk: ^3.12.0
  flutter: ">=1.17.0"

resolution: workspace

dependencies:
  flutter:
    sdk: flutter
  core:
    path: ../core
  design_system:
    path: ../design_system
  localization:
    path: ../localization
  flutter_bloc: ^9.1.1
  freezed_annotation: ^3.1.0
  get_it: ^8.0.3
  go_router: ^14.0.0
  injectable: ^2.5.1

dev_dependencies:
  build_runner: ^2.5.4
  flutter_test:
    sdk: flutter
  freezed: ^3.2.0
  injectable_generator: ^2.8.1
  bloc_test: ^10.0.0
  mocktail: ^1.0.4
  flutter_lints: ^6.0.0
```
