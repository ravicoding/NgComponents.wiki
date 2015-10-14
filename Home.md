# Welcome to the NgComponents wiki!


We are trying to create common component for all possible input types;

    angular.module("ravicoding.Input", [])

    .controller('TestCtrl',function($scope){
        $scope.test="test";
    })
    .directive('raviInput',function() {
        return {

            restricts : 'EA',
            template :'<div> <span>My Test</span> <ng-transclude></ng-transclude></div>',
            transclude:true,
            scope:{

            },
            link : function(scope,element,attr){

            },
            compile : function(element) {

            }

        };

    });
