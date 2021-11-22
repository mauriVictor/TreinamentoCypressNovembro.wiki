Welcome to the TreinamentoCypressNovembro wiki!
Arrticles
/// <reference types="cypress" />

import loginPayload from '../fixtures/login-request.json'
var Chance = require('chance');
var chance = new Chance();

describe.only('Articles', () => {
  beforeEach(() => {
    // cy.visit('login')

    // cy.login()

    // Request URL: https://api.realworld.io/api/users/login
    // Request Method: POST
  
    cy.request({
      method: 'POST',
      url: 'https://api.realworld.io/api/users/login',
      body: loginPayload
    }).then(response => {
      cy.log(response.body.user.token)

      const token = response.body.user.token

      window.localStorage.setItem('jwtToken', token)

    })

    cy.visit('/')

  });

  it('Criar um novo artigo', () => {
    // RouteMatcher
    // RouteHandler 🚨
    // Request URL: https://api.realworld.io/api/articles
    // Request Method: POST

    cy.intercept({
      url: 'https://api.realworld.io/api/articles',
      method: 'POST'
    }).as('postArticles')

    cy.get('[href*=editor]').click()

    const articleTitle = 'Article Example ' + new Date().getTime()

    cy.get('input[ng-model$=title]').type(articleTitle)
    cy.get('input[ng-model$=description]').type(chance.sentence({ words: 7}))
    cy.get('textarea[ng-model$=body]').type(chance.paragraph())
    cy.get('input[ng-model$=tagField]').type('cypress')

    cy.contains('button', 'Publish Article').click()

    cy.wait('@postArticles').then(interception => {
      // cy.log(interception.response.statusCode)

      const slug = interception.response.body.article.slug
      cy.url().should('contain', slug)

    })

    cy.get('h1').should('contain', articleTitle)

  });

});
login
/// <reference types="cypress" />

describe('Login', () => {
    beforeEach(() => {
      cy.visit("login")
    });
  
    it('Autenticar com credenciais válidas', () => {
      
  
      cy.get("input[type=email]").type(Cypress.env('user')) 
      cy.get("input[type=password]").type(Cypress.env('pass')) 
      cy.contains('button', 'Sign in').click()
  
      cy.get('[href*=editor]').should('be.visible')
    });
  
    it('Autenticar com senha incorreta', () => {
      
    });
  
   
  });
cadastro
/// <reference types="cypress" />

describe('Cadastro', () => {

    // HOOKS
    // Antes ou depois de todos ou de cada teste
    // antes de cada teste: acessar a página
  
    beforeEach(() => {
      cy.visit('https://demo.realworld.io/#/register')
    })
  
    // baseUrl + register 
    // https://demo.realworld.io/#/register
  
    it('Cadastro de usuário com credenciais válidas', () => {
  
      // RouteMatcher -> identificação da Rota
      // RouteHandler (opcional) -> manipulação da resposta
  
      cy.intercept({
        method: 'POST',
        pathname: '/api/users'
      }, 
      {
        statusCode: 200,
        fixture: 'cadastro-sucesso'
      }).as('postUsers')
  
      // cy.visit('https://demo.realworld.io/#/register');
  
      cy.get('[ng-model$=username]').type('Test Cypress')
      cy.get('[ng-model$=email]').type('test@mail.com')
      cy.get('[ng-model$=password]').type('123456')
  
      cy.contains('button', 'Sign up').click()
  
      cy.wait('@postUsers')
      
      
    });
  
    it('Cadastro de usuário com e-mail já cadastrado', () => {
      cy.intercept({
        method: 'POST',
        pathname: '/api/users'
      }, {
        statusCode: 422,
        fixture: 'cadastro-email-usado'
      }).as('postUsers')
  
      // cy.visit('https://demo.realworld.io/#/register');
  
      cy.get('[ng-model$=username]').type('Test Cypress')
      cy.get('[ng-model$=email]').type('test@mail.com')
      cy.get('[ng-model$=password]').type('123456')
  
      cy.contains('button', 'Sign up').click()
  
      cy.get('.error-messages').should('contain', 'email has already been taken')
  
      // 
      // 1. assercao do erro exibido na página
      // 2. mock usado no teste
  
    });
  
    it('Cadastro de usuário com username já cadastrado', () => {
      cy.intercept({
        method: 'POST',
        pathname: '/api/users'
      }, {
        statusCode: 422,
        fixture: 'cadastro-username-usado'
      }).as('postUsers')
  
      // cy.visit('https://demo.realworld.io/#/register');
  
      cy.get('[ng-model$=username]').type('Test Cypress')
      cy.get('[ng-model$=email]').type('test@mail.com')
      cy.get('[ng-model$=password]').type('123456')
  
      cy.contains('button', 'Sign up').click()
  
      cy.get('.error-messages').should('contain', 'username has already been taken')
  
      // 
      // 1. assercao do erro exibido na página
      // 2. mock usado no teste
  
    });
  
  });
    
    comentario
  
 /// <reference types="cypress" />
import loginPayload from '../fixtures/login-request.json'
var Chance = require('chance');
var chance = new Chance();
describe('Inserir comentario', () => {
    beforeEach(() => {
    cy.request({
        method: 'POST',
        url: 'https://api.realworld.io/api/users/login',
        body: loginPayload
      }).then(response => {
        cy.log(response.body.user.token)
  
        const token = response.body.user.token
  
        window.localStorage.setItem('jwtToken', token)
  
      })
      cy.visit('https://demo.realworld.io/#/article/Create-a-new-implementation-202')
    });
      
    it('Inserir comentario', () => {

        cy.get('textarea[ng-model]').type(chance.paragraph())
        cy.contains('button', 'Post Comment').click()
        
    });
    
});
